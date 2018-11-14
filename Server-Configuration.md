There are two main system properties that titanoboa server checks during its startup:

**Property**| **Description**
-------------- | ------------
boa.server.dependencies.path | clj file containing a map with external dependencies that need to be loaded - it may contain maven repositories, coordinates and items that need to be required or imported; the dependencies are loaded before the server configuration is which allows for great extensibility, e.g. if proper dependencies are added to external dependencies file then in the server configuration a user may define additional systems for 3rd party RDBS or MQ connection pooling etc...
boa.server.config.path | server configuration clj file - this clj file will be evaluated in `titanoboa.server` namespace and allows for very flexible server configuration since additional code may be executed. Primarily this clj file may alter var `titanoboa.server/server-config`

### External dependencies
External dependencies file sample:
```clojure
{:coordinates [[amazonica "0.3.117" :exclusions [com.amazonaws/aws-java-sdk
                                                 com.amazonaws/amazon-kinesis-client
                                                 com.taoensso/nippy]]
               [com.amazonaws/aws-java-sdk-core "1.11.237"]
               [com.amazonaws/aws-java-sdk-sqs "1.11.237"]
               [com.amazonaws/aws-java-sdk-sns "1.11.237"]
               [com.amazonaws/aws-java-sdk-s3 "1.11.237"]
               [com.amazonaws/aws-java-sdk-ses "1.11.237"]
               [com.amazonaws/aws-java-sdk-ec2 "1.11.237"]
               [clj-pdf "2.2.33"]]
 :require [[amazonica.aws.s3]
           [amazonica.aws.s3transfer]
           [amazonica.aws.ec2]
           [amazonica.aws.simpleemail]
           [clj-pdf.core]]
 :import nil
 :repositories {"central" "https://repo1.maven.org/maven2/"
                "clojars" "https://clojars.org/repo"}}
```

This file is also visible via titanoboa's GUI (under _systems_ tab) and can be edited during runtime. Its changes will trigger automatic reload (in clustered environment all nodes will perform the reload).

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report0.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report0.png )

### Server properties
Server properties sample:
```clojure
(in-ns 'titanoboa.server)
(log/info "Hello, I am core.async server-config and I am being loaded...")
(defonce archival-queue-local (clojure.core.async/chan (clojure.core.async/dropping-buffer 1024)))
(alter-var-root #'server-config
                (constantly {:systems-catalogue
                                              {:core  {:system-def #'titanoboa.system.local/local-core-system
                                                       :worker-def #'titanoboa.system.local/local-worker-system
                                                       :autostart  true}}
                             :job-folder-path "job-folders/"
                             :enable-cluster false
                             :jetty {:join? false
                                     :port 3000}
                             :auth? false
                             :systems-config {:core
                                              {:new-jobs-chan (clojure.core.async/chan (clojure.core.async/dropping-buffer 1024))
                                               :jobs-chan (clojure.core.async/chan (clojure.core.async/dropping-buffer 1024))
                                               :finished-jobs-chan archival-queue-local
                                               :eviction-interval (* 1000 60 5)
                                               :eviction-age (* 1000 60 60)}}}))
```
This is probably the most minimalist server configuration. It contains [Systems](https://github.com/mikub/titanoboa/wiki#Systems) catalogue with just one [core system](https://github.com/mikub/titanoboa/wiki#core-systems). This core system just uses local (in-memory) core.async [job channel] (https://github.com/mikub/titanoboa/wiki#job-channel). There is no other [non-core](https://github.com/mikub/titanoboa/wiki#non-core-systems) system defined - none to archive jobs (these end up in another core.async channel) or to secure the server etc.

Following sample is more extensive as it contains an archival system (that archives processed jobs into a postgres DB) and a security system (that verifies user credentials against a database). It also contains yet another system "test-db" that presumably contains another DB connection pool that is probably used from some workflow:
```clojure
(in-ns 'titanoboa.server)
(log/info "Hello, I am core.async server-config and I am being loaded...")
(defonce archival-queue-local (clojure.core.async/chan (clojure.core.async/dropping-buffer 1024)))
(alter-var-root #'server-config
                (constantly {:systems-catalogue
                                               {:core  {:system-def #'titanoboa.system.local/local-core-system
                                                        :worker-def #'titanoboa.system.local/local-worker-system
                                                        :worker-count 2
                                                        :autostart  true}
                                                :test-db {:system-def #'titanoboa.system.jdbc/jdbc-pool
                                                          :autostart  true}
                                                :archival-system {:system-def #'titanoboa.system.local/archival-system
                                                                  :autostart  true}
                                                :auth-system {:system-def #'titanoboa.system.auth/auth-system
                                                              :autostart  true}}
                             :jobs-repo-path "repo/"
                             :steps-repo-path "step-repo/"
                             :job-folder-path "job-folders/"
                             :log-file-path "titanoboa.log"
                             :enable-cluster   false
                             :jetty {:ssl-port 443
                                     :join? false
                                     :ssl? true
                                     :http? false
                                     :keystore "keystore.jks"
                                     :key-password  "somepwdgoeshere"}
                             :archive-ds-ks [:archival-system :system :db-pool]
                             :auth-ds-ks [:auth-system :system :db-pool]
                             :auth? true
                             :auth-conf {:privkey "auth_privkey.pem"
                                         :passphrase "Ilovetitanoboa!"
                                         :pubkey  "auth_pubkey.pem"}
                             :systems-config {:core
                                              {:new-jobs-chan (clojure.core.async/chan (clojure.core.async/dropping-buffer 1024))
                                               :jobs-chan (clojure.core.async/chan (clojure.core.async/dropping-buffer 1024))
                                               :finished-jobs-chan archival-queue-local}
                                              :archival-system
                                              {:jdbc-url "jdbc:postgresql://localhost:5432/mydb?currentSchema=titanoboa"
                                               :user "postgres"
                                               :password "postgres"
                                               :finished-jobs-chan archival-queue-local}}}))
```
