1. Install delve: https://github.com/go-delve/delve/blob/master/Documentation/installation/osx/install.md
2. Set up configurations in your settings:
   * go.gopath. See https://github.com/Microsoft/vscode-go/wiki/GOPATH-in-the-VS-Code-Go-extension
   * go.inferGopath. See https://github.com/Microsoft/vscode-go/wiki/GOPATH-in-the-VS-Code-Go-extension
3. Set up configurations in launch.json
   Here is example for jx command:
```
{
   // Use IntelliSense to learn about possible attributes.
   // Hover to view descriptions of existing attributes.
   // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
   "version": "0.2.0",
   "configurations": [
       {
           "name": "Launch",
           "type": "go",
           "request": "launch",
           "mode": "exec",
           "program": "/Users/sonyali/go/src/github.com/jenkins-x/jx/build/jx",
           "env": {},
           "args": [
               "import", "~/kubernetes/jxdemo/demo070512",
               "--git-provider-url", "https://bitbucket.org",
               "--url", "https://sonyafenge@bitbucket.org/futurewei/demo070512.git",
               "--org", "futurewei"
                "--batch-mode", "true"
           ]
       }
   ]
}
```
4. before you started debug, ensure run "make build" to include your update to $GOPATH/src/github.com/jenkins-x/jx/build/jx