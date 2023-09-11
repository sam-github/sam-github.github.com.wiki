# Go

https://github.com/nikolaydubina/go-recipes

https://github.com/DataDog/go-profiler-notes/blob/main/guide/README.md

https://www.alexedwards.net/blog/which-go-router-should-i-use

https://dmitryfrank.com/articles/mocking_time_in_go



    # with libc
    sudo cgcreate -t katco:katco -a katco:katco -g memory:goplsgroup
    sudo cgset -r memory.limit_in_bytes=$((8*1024*1024*1024)) goplsgroup
    # in emacs init
    (setq lsp-auto-guess-root t ; to translate emacs's concept of a project into a
    gopls project (without this, gopls went from freezing my laptop to crashing)
	    lsp-clients-go-server "cgexec"
		    lsp-clients-go-server-args (list "-g" "memory:/goplsgroup"
		    "gopls"))

    while pidof gopls; do ps -C gopls v; sleep 1; done; dmesg | grep oom_reaper

https://github.com/dave/courtney

loov/goda - dep tracking inside a monorepo, output to dot, and other?

- go help module-get
- https://itnext.io/golang-error-handling-best-practice-a36f47b0b94c

https://www.dropbox.com/s/ktpqgw14065pumq/AG%20-%20J%20Amsterdam%20-%20Working%20with%20Errors.pdf?dl=0 

https://go101.org/article/channel-use-cases.html

https://leanpub.com/12fa-docker-golang

https://github.com/dave/courtney

https://blog.carlmjohnson.net/post/2020/go-cli-how-to-and-advice/

### go projects

wtf:
- wtf encryption, https://github.com/wtfutil/wtf/issues/517

- multi-ctx, try it: https://github.com/wtfutil/wtf/issues/809
  - KUBECONTROL doesn't work?


promclient:
XXX this means context is not passed everywhere... fix it?
- https://godoc.org/github.com/prometheus/client_golang/prometheus/promhttp#HandlerOpts
// applied if Timeout is 0 or negative. Note that with the current
// implementation, reaching the timeout simply ends the HTTP requests as
// described above (and even that only if sending of the body hasn't
// started yet), while the bulk work of gathering all the metrics keeps
// running in the background (with the eventual result to be thrown
// away). Until the implementation is improved, it is recommended to
// implement a separate timeout in potentially slow Collectors.




graceful shutdown?
- https://gist.githubusercontent.com/wayneashleyberry/ecf6c40d80e95ab299f0c0a772b4c554/raw/b08476d8768870f95f868622fbdfcb46234acbf4/main.go
- https://medium.com/over-engineering/graceful-shutdown-with-go-http-servers-and-kubernetes-rolling-updates-6697e7db17cf
  - should stop saying "ready" on /ready!
    - The readiness probes on those running pods should start failing as they
      are not accepting new traffic, but only closing any open connections

https://thanos.io/contributing/coding-style-guide.md/

https://tpaschalis.github.io/goroutines-size/

https://gbws.io/articles/instrumentation-in-go/

https://nullprogram.com/blog/2018/06/10/

https://eli.thegreenplace.net/2020/optional-json-fields-in-go/



## setup/tools:
- go.md: example: https://github.com/fatih/vim-go-tutorial/blob/master/vimrc#L125
- https://github.com/w0rp/ale - good for js too?
- https://github.com/fatih/gomodifytags
- https://arslan.io/2016/03/16/navigation-between-functions-and-types-in-vim-go/
  - `[[` and `]]`
  - install ctrlp
- go vet: run it on save?
- go test -race
- https://github.com/myitcv/gobin useful?

## tools package pattern
- https://github.com/go-modules-by-example/index/blob/master/010_tools/README.md
- https://github.com/golang/go/wiki/Modules#how-can-i-track-tool-dependencies-for-a-module

## args and env

- https://github.com/spf13/pflag - posix syntax, no env mapping
- https://github.com/kouhin/envflag - go syntax, env mapping

## grpc

- protoc: system install, it depends on C libs
  - aptitude install protobuf-compiler
  - apk update && apk add protoc
- protoc-gen-go: go install
  - go get -u github.com/golang/protobuf/protoc-gen-go

Conventions:
- https://developers.google.com/protocol-buffers/docs/style
- .proto in ./api/, or ./api/vX/
- `//go:generate protoc -I .../api --go_out=plugins=grpc:.../api .../api/api.proto`
- to make `go get` work, commit compiler output
- go import: google.golang.org/grpc
- https://jbrandhorst.com/post/grpc-errors/

Metadata:
- https://github.com/grpc/grpc-go/blob/master/Documentation/grpc-metadata.md

Tools:
- https://github.com/uber/prototool
- https://github.com/pseudomuto/protoc-gen-doc
- https://github.com/ckaznocha/protoc-gen-lint

Testing:
- https://google.golang.org/grpc/test/bufconn
- example: https://stackoverflow.com/questions/42102496/testing-a-grpc-service
  - ... or shorty

Middleware aka "interceptors":
- https://github.com/grpc-ecosystem/go-grpc-middleware/tree/master/logging/zap

## Parser-generators

- yacc: https://godoc.org/golang.org/x/tools/cmd/goyacc
- PEG: https://github.com/mna/pigeon

## Logging

- uber/zap
- github.com/go-logr/logr ... which can use zap as its log dest

## errors:
- https://godoc.org/golang.org/x/xerrors
- https://godoc.org/golang.org/x/sync/errgroup
- https://www.digitalocean.com/community/tutorials/creating-custom-errors-in-go
- https://peter.bourgon.org/blog/2019/09/11/programming-with-errors.html
  - summary of xerrors because API docs are confusing, xerrors is go 1.13 errors
! Always wrap an unhandled lower-level error before returning it to a caller: `fmt.Errorf("...: %w", err)`
! Prefer using errors.Is over checking plain equality, e.g. if err == ErrFoo;
!   and prefer using errors.As over plain type assertions, e.g. if e, ok :=
!   err.(MyError), because the plain versions don’t perform unwrapping.
  - play: https://play.golang.org/p/Oqh6KKgjm3g
! In this way, idiomatic Go code naturally has its “happy path” logic at the
! first indent level, and all the “sad path” logic at the second indent level.
   if err != nil {
      sad;
      return;
   }
   happy;


## Research:

- https://encore.dev/blog/advanced-go-concurrency

- https://pace.dev/blog/2018/05/09/how-I-write-http-services-after-eight-years

- try GODEBUG

https://eli.thegreenplace.net/2020/graceful-shutdown-of-a-tcp-server-in-go/

- https://www.efekarakus.com/golang/2019/12/29/working-with-interfaces-in-go.html

XXX net/http/pprof
  https://medium.com/@arash.cordi/how-we-optimized-our-dns-server-using-go-tools-d753e1a5e709
XXX https://golang.org/pkg/expvar/
  - add some app specific metrics

XXX rewrite using workgroups, or context?
- https://dave.cheney.net/practical-go/presentations/qcon-china.html#_never_start_a_goroutine_without_knowning_when_it_will_stop

XXX https://coreos.com/blog/introducing-operator-framework
XXX typo: https://github.com/coreos/prometheus-operator/blob/53cee6376f5f7c45a2ff8a15a60dd342eb662ddc/cmd/operator/main.go#L96
XXX try the prometheus operator...

- sqlx allows scan a sql.db query row into a struct, try it out

- http middleware:
  - https://github.com/urfave/negroni
  - chi vs gorilla?
    - https://github.com/go-chi/chi looks really nice for REST!

- https://golang.org/pkg/net/http/#Hijacker for going to or from tcp?
  - write example code

- https://golang.org/pkg/net/http/#Server.Shutdown
  - https://www.alexsears.com/2019/10/fun-with-concurrency-in-golang/

## 

Projects, get involved?
- https://github.com/square/go-jose
- https://github.com/drakkan/sftpgo/issues/46

https://docs.datadoghq.com/logs/log_collection/go/
https://www.datadoghq.com/blog/go-logging/
- they recommend logrus, though nod to https://github.com/golang/glog
- docker: https://docs.docker.com/config/containers/logging/configure/
- k8s: https://kubernetes.io/docs/concepts/cluster-administration/logging/
- custom?: log to file, run datadog (or similar) aggregator to collect files
- standardize msgs:
  https://www.datadoghq.com/blog/go-logging/#implement-a-standard-logging-interface
- generate x-trace at edge, or every request that is missing it, x-span for
  every outgoing request, x-parent, ....
  - learn: OpenTracing

https://github.com/mitchellh/gon

golang addons: https://caddyserver.com/ claims modules with only one binary
what does that mean?

Language:

XXX review the slice exercises in the book
XXX review https://dave.cheney.net/2018/07/12/slices-from-the-ground-up

XXX variable length args func(a ...int) { 
-- passed in, its a slice?
- can a slice be destructured at call-time int vargs?

XXX more understanding of interfaces, and implementing of funcs on ptrs
vs values. https://godoc.org/golang.org/x/xerrors#As is a decent example to
understand, reread, considering the below:
! Always declare methods on `*T`, not T:
  - https://dave.cheney.net/2016/03/19/should-methods-be-declared-on-t-or-t
  - https://golang.org/doc/faq#different_method_sets

! Always init structs with field tag names
! Add String() method to enumed/iota consts, with https://godoc.org/golang.org/x/tools/cmd/stringer
! Always start enums at 1 with `const {Start State = iota + 1, ...`, so default
  value is not a defined value. Or make 0 explicitly `Undefined`.
- https://arslan.io/2015/10/08/ten-useful-techniques-in-go/

https://forums.docker.com/t/set-default-network-name-for-compose/36779/2

https://dev.to/azure/kubernetes-from-the-beginning-part-i-4ifd

https://github.com/uber-go/guide/blob/master/style.md

example of app with integration testing:
- https://semaphoreci.com/community/tutorials/building-and-testing-a-rest-api-in-go-with-gorilla-mux-and-postgresql

## modules:

- https://blog.golang.org/v2-go-modules - not really good advice... :-(
XXX https://blog.golang.org/migrating-to-go-modules
XXX https://medium.com/@adiach3nko/package-management-with-go-modules-the-pragmatic-guide-c831b4eaaf31
XXX https://www.digitalocean.com/community/tutorials/how-to-write-packages-in-go

testing:
- https://medium.com/@povilasve/go-advanced-tips-tricks-a872503ac859
- https://github.com/davecgh/go-spew
- https://medium.com/@taowen/go-test-coverage-for-multi-package-project-d4f36f2b573a

Best practices:
https://github.com/dominikh/go-tools
https://github.com/kisielk/errcheck
https://github.com/gordonklaus/ineffassign
> We recommend using gosec, go-vet, and staticcheck, at a minimum.

https://github.com/goreleaser/goreleaser

useful for generating API tests?
- https://golang.org/pkg/testing/quick/
  - better of above: https://github.com/leanovate/gopter
- https://github.com/dvyukov/go-fuzz
- see: https://blog.trailofbits.com/2019/11/07/attacking-go-vr-ttps/ "Property
  testing"
> In practice, we recommend using:
>
>    dvyukov/go-fuzz to build harnesses for components parsing input,
>    google/gofuzz for testing structure validations,
>    leanovate/gopter for augmenting existing unit and integration tests and
>      testing specification correctness, and
>    trailofbits/krf and trailofbits/on-edge for testing error handling.
> All of these tools, with the exception of KRF, require a bit of effort to use
> in practice.
perf:
XXX pprof, try it out on go-cloud-1
XXX https://www.youtube.com/watch?v=nok0aYiGiYA -- Cheney, profiling

always build with -race in dev?

go benchmark has the ability to print allocs per operation

XXX p.198, too tired to understand, re-read later

https://talks.golang.org/2012/concurrency.slide#25 - generator function
try select... also, how to select across a set?
  select { case output <- <-input: ...    // works? pike does
   case: t <- input: output <- t // which blocks on output

select, default allows polling

https://blog.golang.org/advanced-go-concurrency-patterns


XXX I don't get what the race is:
- https://dave.cheney.net/2015/11/18/wednesday-pop-quiz-spot-the-race

XXX interpreter: https://blog.containo.us/announcing-yaegi-263a1e2d070a

XXX go generators, ways of generating code that could be templated?

XXX read: net.Dial, net

XXX tls, https, encryptanywhere
- https://github.com/go-acme/lego

XXX https://github.com/urfave/cli

XXX can I rewrite to errgroup without context? context appears unused

package main

import (
    "context"
    "fmt"
    "io/ioutil"
    "os"

    "golang.org/x/sync/errgroup"
)

func readFiles(ctx context.Context, files []string) ([]string, error) {
    g, ctx := errgroup.WithContext(ctx)

    results := make([]string, len(files))

    for i, file := range files {
        i, file := i, file
        g.Go(func() error {
            data, err := ioutil.ReadFile(file)
            if err == nil {
                results[i] = string(data)
            }
            return err
        })
    }

    if err := g.Wait(); err != nil {
        return nil, err
    }
    return results, nil
}

func main() {
    var files = []string{
        "file1",
        "file2",
    }

    results, err := readFiles(context.Background(), files)
    if err != nil {
        fmt.Fprintln(os.Stderr, err)
        return
    }
    for _, result := range results {
        fmt.Println(result)
    }
}

XXX read context docs!
- See https://blog.golang.org/context for example code for a server that uses
  Contexts
XXX https://www.ardanlabs.com/blog/2019/09/context-package-semantics-in-go.html

XXX monitors https://medium.com/@blanchon.vincent/go-monitor-pattern-9decd26fb28
XXX http://nesv.github.io/golang/2014/02/25/worker-queues-in-go.html
XXX https://gist.github.com/harlow/dbcd639cf8d396a2ab73
XXX https://blog.golang.org/pipelines

XXX https://blog.jbowen.dev/2019/09/using-so_peercred-in-go/

XXX git-walk:
- https://github.com/timtadh/getopt
- https://preslav.me/2019/07/09/adding-version-information-to-go-binaries/
- run go test -race
  - https://blog.golang.org/race-detector
  XXX fails! see https://github.com/dsoprea/go-logging/issues/1
    update to newer?
- run go vet

XXX "go run ." should catch sigint/term and send it to it's child, or Kill()
its child, which should be reasonably portable, even to Windows
- https://github.com/golang/go/blob/master/src/cmd/go/internal/base/base.go#L159-L170


## Boilerplate

- https://github.com/karlkeefer/pngr/blob/master/golang/errors/errors.go
- https://github.com/jordan-wright/http-boilerplate/blob/master/cmd/boilerplate/main.go
- https://lets-go.alexedwards.net/sample/02.00-foundations.html
- https://peter.bourgon.org/go-best-practices-2016/#repository-structure
- https://github.com/jordan-wright/http-boilerplate
- https://github.com/golang-standards/project-layout
- https://github.com/takama/k8sapp
- https://github.com/gilcrest/go-api-basic



## Concurrency in Go

XXX  "Concurrency in Go" (~/Downloads pdf)

## ....

XXX https://github.com/Pungyeon/clean-go-article
XXX https://dave.cheney.net/2013/04/30/curious-channels
XXX https://www.oreilly.com/learning/run-strikingly-fast-parallel-file-searches-in-go-with-sync-errgroup
XXX https://blog.golang.org/pipelines
XXX https://www.jernejsila.com/2017/12/23/error-handling-concurrent-programs-golang/
XXX read https://golang.org/doc/effective_go.html#names
XXX read https://golang.org/doc/faq
XXX read https://golang.org/doc/effective_go.html
XXX https://www.youtube.com/watch?v=f6kdp27TYZs
XXX https://www.youtube.com/watch?v=QDDwwePbDtw
XXX read https://golang.org/ref/spec
XXX read https://blog.golang.org/defer-panic-and-recover
XXX read https://blog.golang.org/go-slices-usage-and-internals
XXX read https://golang.org/pkg/strings/
XXX https://golang.org/doc/


## Archive

Advice:
- https://dave.cheney.net/practical-go/presentations/qcon-china.html
- https://medium.com/rungo/anatomy-of-modules-in-go-c8274d215c16
- https://medium.com/@nate510/don-t-use-go-s-default-http-client-4804cb19f779
- https://building.echo.co.uk/microservices-opinions-and-advice/
  - specific advice on log vs trace...
  - Prometheus / Zipkin / Grafana - our holy trinity of monitoring
- Walk-throughs:
  - Node.js: https://github.com/danielfm/prometheus-for-developers
  - Go: https://alex.dzyoba.com/blog/go-prometheus-service/, slightly
    out of date, promclient's APIs have changed slightly.
  - [Go production app](https://blog.gopheracademy.com/advent-2017/kubernetes-ready-service/)


Tools:

- https://github.com/valyala/fasthttp
  - optim tips: https://github.com/valyala/fasthttp#fasthttp-best-practices
  - https://github.com/valyala/fasthttp#tricks-with-byte-buffers
  - https://godoc.org/github.com/valyala/fasthttp/reuseport
