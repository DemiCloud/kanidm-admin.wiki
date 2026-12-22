# Architecture

    cmd/kanidm-admin   flags, wiring
    internal/app     DemiGlass views, shared by window and terminal
    internal/kanidm  REST client for /v1/...

One widget tree runs on every DemiGlass backend. Network calls run off the UI thread and post results back with `App.Post`.
