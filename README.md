# ~steps to setup code.js

- **DEFINATION :**

Node.js is an **open-source**, **cross-platform**, JavaScript runtime environment that allows developers to run JavaScript code **outside of a web browser**, typically on the server side.

- **STEPS**

STEP 1 : visit the site (https://nodejs.org/en).

STEP 2 : Go to the download button.

STEP 3 : Select **v22 LTS** version for **LINUX** using **NVM** with **NPM**

STEP 4 : Go to the ubuntu terminal and paste the following commanmds one after the other :

  ```curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash```

```\. "$HOME/.nvm/nvm.sh"```

```nvm install 22```

```node -v # Should print "v22.20.0".```

```npm -v # Should print "10.9.3".```

STEP 5 : To verify the node.js code in terminal use the following commands :

 Verify the Node.js version:

```node -v # Should print "v22.20.0".```

Verify npm version:

```npm -v # Should print "10.9.3".```

If the node.js version prints **"v22.20.0".** and npm version prints  **"10.9.3".** then node.js is succesfully installed in linux. 
