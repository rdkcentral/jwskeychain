# jwskeychain

A Go library for handling certificate-based trust chain secured JWS and JWTs.

[![Build Status](https://github.com/rdkcentral/jwskeychain/actions/workflows/ci.yml/badge.svg)](https://github.com/rdkcentral/jwskeychain/actions/workflows/ci.yml)
[![Apache V2 License](http://img.shields.io/badge/license-Apache%20V2-blue.svg)](https://github.com/rdkcentral/jwskeychain/blob/main/LICENSE)
[![GitHub Release](https://img.shields.io/github/release/rdkcentral/jwskeychain.svg)](https://github.com/rdkcentral/jwskeychain/releases)
[![GoDoc](https://pkg.go.dev/badge/github.com/rdkcentral/jwskeychain)](https://pkg.go.dev/github.com/rdkcentral/jwskeychain)

> [!NOTE]
> This repository moved from [xmidt-org/jwskeychain](https://github.com/xmidt-org/jwskeychain).
> The Go module path is now `github.com/rdkcentral/jwskeychain`. To migrate, change
> imports of `github.com/xmidt-org/jwskeychain` to `github.com/rdkcentral/jwskeychain`.

## Features

- Extracts and validates the certificate chains from JWS/JWTs against trusted roots.
- Customizable trust policies and options
- `v1` of this library works with lestrrat-go `v2`
- `v2` of this library works with lestrrat-go `v3`

## Installation

To install the library, use `go get`:

```sh
go get github.com/rdkcentral/jwskeychain
```
