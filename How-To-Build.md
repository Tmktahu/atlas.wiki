# How To Build

Atlas functions on Electron and Vue via Node.js. I used Node v14.17.4 for development and I prefer to used Yarn for my package manager.

1. Clone the repository.
2. CD into the base directory along with the package.json file.
3. Run a `yarn install` or `npm install` depending on your preference.
4. Run `yarn electron:build` or `npm electron:build` to compile the project into a portable executable.
5. You will find the executable in the `dist_electron` folder.