Welcome to the mvn-java-parent wiki!

How to run the profile update-license-header with 8 threads from the cli:

```bash
mvn -Pupdate-license-header -B --threads 8 clean license:format
```

For check if javadoc are valid you can run following command:

```bash
mvn -B -Dmaven.test.skip=true -DskipTests --threads 8 javadoc:javadoc
```
This is important if you want to deploy.