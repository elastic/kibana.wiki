Here are some notes about the process we use to run releases. The code for building kibana and pushing the release is a part of the repo but there are a few manual steps in the process.

# Prereqs

Before running the release you need to have credentials for s3 that will allow you to upload the builds for the download.elastic.co bucket.

## Setup credentials

 1. Get the keys from another contributor and place in a `.aws-config.json` file at the root of the kibana repo. Use the following format:
    
   ```json
   {
     "key": "<access key>",
     "secret": "<secret>"
   }
   ```

 2. Make a copy of this file outside of the repo, in case it gets deleted (via `git clean` for instance)


# Creating a build

You'll create multiple snapshot builds for internal testing and QA. For the final release, you'll end up repeating these steps in addition to a few others.

 1. Make sure you're on the branch with all of the relevant commits you want to build
 2. Clean out all changes (including .DS_Stores files and other hidden files)

   ```sh
   git clean -fdxn -e ".aws-config.json" -e "config/kibana.dev.yml"
   ## check files that would be removed
   git clean -fdx -e ".aws-config.json" -e "config/kibana.dev.yml"
   ```

 3. Check your node version

 It's imperative that you are using the exact same node version that is listed in `.node-version` and `package.json`. Manually double check that:

   ```sh
   node -v
   ```

 4. Install node modules
 
   ```sh
   npm install
   ```

 5. Run the release task
   
   ```sh
   node_modules/.bin/grunt release
   ```

 6. Distribute links to the team so they can test


# Creating the final release build

When all QA is finished and you're ramping up to do the official release, you'll need to create the final build.

 1. Make sure you're on the release branch
 2. Replace all instances of previous version with new version (`4.2.0-snapshot` to `4.2.0` for example)
   1. package.json
     - `"version"` field
   2. README.md
     - title
     - snapshot urls
 3. Commit those changes. If you need to make any last minute changes/commits to this version, make sure this commit is the latest on the branch.

   ```sh
   git commit -a -m "version <version>"
   ```
 Do not push this commit until the actual release, otherwise people will start using it and it's always possible that you'll need to push new commits up until the last minute.

 4. Tag that commit. If you need to add last minute changes/commits to this version, make sure to update this tag.

   ```sh
   git tag "v<version>"
   ```
 Do not push this tag until the actual release, otherwise people will start using it and it's always possible that you'll need to push new commits up until the last minute.

 5. Follow the instructions from [Creating a build](https://github.com/elastic/kibana/wiki/Release-Process#creating-a-build) above

# Release day

 1. As part of the organized release day activities, you'll need to push the kibana artifacts that you created:

   ```sh
   git push upstream <branch>
   git push upstream v<version>
   ```
 2. Make sure there is a blog post, the downloads page is updated including links to release notes and this verion's readme, there's a forum post, and there's a tweet.