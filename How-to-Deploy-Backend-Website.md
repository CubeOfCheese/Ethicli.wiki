# How to Deploy
1. Make sure you are on master and have pulled the most current version.
2. Test out the extension/website/backend to make sure everything is working as you expect.
3. run `mvn package`
4. `gcloud app deploy <target/Ethicli-X-X.jar>` where the Xs represent the current version number found in pom.xml

To deploy without sending traffic to the new version:

Replace step 4 with `gcloud app deploy <target/Ethicli-X-X.jar> --no-promote`[*](https://cloud.google.com/appengine/docs/standard/go111/testing-and-deploying-your-app)
