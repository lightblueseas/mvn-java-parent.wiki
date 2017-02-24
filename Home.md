Welcome to the mvn-java-parent wiki!

How to run the profile update-license-header with 8 threads from the cli:

```shell
mvn -Pupdate-license-header -B --threads 8 clean license:format
```