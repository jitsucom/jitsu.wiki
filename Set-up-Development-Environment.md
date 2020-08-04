**EventNative** is written in Go with small part is written in JavaScript (tracking client-side code).

## Go installation

- [Download and install Go](https://golang.org/dl/)
- Setup $GOPATH as /path_to_dir_where_all_projects_will_be 
(e.g. */Users/sburykin/Projects/go*). This dir will be include following structure:
src/github.com/"company_name"/"project_name".
- Add go bin to $PATH
- Download and add to PATH [mail/easyjson lib](https://github.com/mailru/easyjson).

## Clone service

- Clone [EventNative repo](https://github.com/ksensehq/eventnative) to *$GOPATH/src/github.com/ksensehq/eventnative*
- run command: `go mod tidy`

## NPM build

All client-side code is located in web/ folder. It can be built separately (also NPM build is a part of Go Makefile). Following commands are supported:
 - `npm run build`. Will produce a compressed and minified javascript
 - `npm run devserver` runs a simple echo server that accepts JSON from tracker.js and outputs in to stdout. It's usefull for debugging client-side code without running Go server