# Rest API Documentation

## Job Definitions Repository

### Get all head revisions

#### Request
Request method | Content type | Syntax
-------------- | ------------ | -------
GET | application/transit+json <br> application/transit+msgpack | /repo/jobdefinitions

#### Response
Returns a map of all job definitions that exist in the repository. For each job definition, only the latest (head) revision is returned.

#### Example Response - Decoded Transit

```clojure
{"test" {:first-step "step1",
                :name "test",
                :type nil,
                :properties {:name "World"},
                :steps [{:id "step1",
                         :type :custom,
                         :supertype :tasklet,
                         :next [[false "step2"] [true "step3"]],
                         :workload-fn #titanoboa.exp.Expression{:value "(fn [p] 
                                                                        {:message (str \"Hello \" (:name p)) :return-code (nil? (:name p))})",
                                                                :type nil},
                         :properties {}}
                        {:id "step2",
                         :type :custom,
                         :supertype :tasklet,
                         :workload-fn #titanoboa.exp.Expression{:value "(fn [p]\n{:message (str (:message p) \"!\")})",
                                                                :type nil},
                         :next [],
                         :properties {}}
                        {:id "step3",
                         :type :custom,
                         :supertype :tasklet,
                         :workload-fn #titanoboa.exp.Expression{:value "(fn [p]
                                                                        {:message (str (:message p) \"nobody!\")})",
                                                                :type nil},
                         :next [],
                         :properties {}}],
                :revision 2}}
```

### List head revisions' numbers

#### Request
Request method | Content type | Syntax
-------------- | ------------ | -------
GET | application/transit+json <br> application/transit+msgpack | /repo/jobdefinitions/heads

#### Response
Returns a map of the latest revision number of each job definition that exists in the repository. 

#### Example Response - Decoded Transit

```clojure
{"test" 2}
```
