Here are some notes about the process we use to run releases. The code for building kibana and pushing the release is a part of the repo but there are a few manual steps in the process.

# prereqs

Before running the release you need to have credentials for s3 that will allow you to upload the builds for the download.elastic.co bucket.

## getting your credential

 1. file a ticket with infra requesting aws credentials
 1. login to aws and create an IAM access token for this purpose
   1. visit “Identity & Access Management”
   1. Select “Users”
   1. click your user account
   1. Create an access key under "Security Credentials > Access Keys”
 1. copy the keys to a `.aws-config.json` file at the root of the kibana repo. Use the following format:
    
   ```json
   {
     "key": "<access key>",
     "secret": "<secret>"
   }
   ```

 1. Make a copy of this file outside of the repo, in case it gets deleted (via `git clean` for instance)


# running the release
 1. pull the latest version from release branch
 1. replace all instances of previous version with new version (`4.2.0-snapshot` to `4.2.0-beta1` for example)
   1. package.json
     - `"version"` field
   2. README.md
     - title
     - snapshot urls
 1. commit those changes

   ```sh
   git commit -a -m “version <version>”
   ```

 1. tag that commit

   ```sh
   git tag “v<version>"
   ```

 1. clean out all changes (including .DS_Stores files and other hidden files)

   ```sh
   git clean -fdxn -e ".aws-config.json" -e "config/kibana.dev.yml"
   ```

 1. install node modules
 
   ```sh
   npm install
   ```

 1. run the release task
   
   ```sh
   grunt release
   ```

 1. distribute links to the team so they can test
 1. once verified push commit and tag to upstream

   ```sh
   git push upstream <branch>
   git push upstream v<version>
   ```