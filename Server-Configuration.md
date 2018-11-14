There are two main system properties that titanoboa server checks during its startup:

**Property**| **Description**
-------------- | ------------
boa.server.dependencies.path | clj file containing a map with external dependencies that need to be loaded - it may contain maven repositories, coordinates and items that need to be required or imported; the dependencies are loaded before the server configuration is which allows for great extensibility, e.g. if proper dependencies are added to external dependencies file then in the server configuration a user may define additional systems for 3rd party RDBS or MQ pooling etc...
boa.server.config.path | server configuration clj file - this clj file will be evaluated in `titanoboa.server` namespace and allows for very flexible server configuration since additional code may be executed. Primarily this clj file may alter var `titanoboa.server/server-config`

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
