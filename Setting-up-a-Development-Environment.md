# Install MYR
1. Install Node.js (a JavaScript Runtime) via NVM. Follow the direction from the [NVM website](https://github.com/nvm-sh/nvm) to install it on your OS.
1. Run `nvm install 10.13` to install Node 10.13.
1. Run `nvm use 10.13 --default` to set the Node version.
1. Install [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).
1. Install [Yarn](https://yarnpkg.com/lang/en/docs/install/).
1. Install [VSCode](https://code.visualstudio.com/).
1. Add the following extensions to VSCode.
  * NPM Intellisense
  * GitLens
 * ESLint
1. Install React Dev Tools in Google Chrome.
1. Visit [github.com/engaging-computing/MYR](https://github.com/engaging-computing/MYR). In the top right corner, click "Fork" and follow the directions.
1. On your computer, run the following commands. (This requires git to be installed.)
```
git clone https://github.com/[your-username]/MYR.git  
cd MYR  
git remote add upstream https://github.com/engaging-computing/MYR.git
```
1. Run `yarn install` to download required packages.
1. Add the Firebase key file to /src/keys/firebase.js. Ask a team member for this file.
1. Run `yarn start` to start the server.
1. Navigate to localhost:3000 in your browser to see your local server!

## Notes  
Some features such as snapshots and courses require a running backend. The backend must first be installed and then running at the same time as the MYR server is running. The directions for installing the MYR backend are located in the wiki for that project.