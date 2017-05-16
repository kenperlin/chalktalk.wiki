# Installing Chalktalk
## Prerequise
Next, ensure you have [Node.js](https://nodejs.org/en/) installed.

## Install
Begin by downloading or cloning the Chalktalk repository in full, then install the server's npm dependencies

```
git clone git@github.com:kenperlin/chalktalk.git   # download chalktalk via git
cd ./chalktalk/server/
npm install                                        # install chalktalk server's dependencies in server/node_modules
```

# Running Chalktalk

## macOS or Linux

You should be able to just run the `run` script from the terminal. This will run a node.js server in the background and try to automatically open Chrome to the Chalktalk URL.

(If you want to use another browser, you can, by going to <localhost:11235>.)

## Windows

The `run` script doesn't work on Windows, but you can still run Chalktalk by running `node server/main.js`, and then navigating to <localhost:11235> in any modern browser.