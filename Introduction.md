## Introduction

This document describes the high level software architecture of Minio object storage server.

It is intended for developers who want to [contribute](https://github.com/minio/minio/blob/master/CONTRIBUTING.md) to the development of Minio as well as people generally interested in the design of Minio.

At its heart Minio is essentially a web server serving large binary blobs over HTTP that are either stored on disk (for put operations) or read from disk (for get operations). It is designed with scalability and simplicity in mind and has been developed from the ground up in Go.

<blockquote class="imgur-embed-pub" lang="en" data-id="a/0G8e1eO"><a href="//imgur.com/0G8e1eO"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>