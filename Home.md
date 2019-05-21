1. Clone the repo with command `git clone "RepoURL"`
2. Quick info:
   - master branch is used only for build files which are needed for Azure to get the project deployed
   - dev branch is the place where project is stored
   - if you want to run project in local environment you need to use dev branch
3. Use the command `git checkout dev` inside the project folder to go in dev branch
4. Open terminal and `run npm install`
5. Run command `ng serve -o`
6. If the app cannot run, execute the command `npm install angularfire2 --force --save` then back to step 5


Build command `ng build --prod --base-href "https://madan-trade.azurewebsites.net/home"`