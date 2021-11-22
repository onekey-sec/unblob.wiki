If you want to submit a new format handler to unblob, it needs to come up with its own set of integration tests.

## Overview

We've implemented integration tests this way:
1. pytest picks up integration test files corresponding to your handler in `test/integration/type/handler_name/__input__` directory
2. pytest runs unblob on all the integration test files it picked up in the first step
3. pytest runs `diff` between the temporary extraction directory and `test/integration/type/handler_name/__output__`
4. if no differences are observed the test pass, otherwise it fails

## Recommendations

We recommend unblob handlers developer to create integration test files that cover **all the possible scenarios of their specific format**.

That includes different endianness, different versions, different padding, different algorithms. An excellent example of this are the integration test files for JFFS2 filesystems where we have filesystems covering both endianness (big endian, little endian), with or without padding, and with different compression algorithms (no compression, zlib, rtime, lzo):

```console
./fruits.new.be.zlib.padded.jffs2
./fruits.new.be.nocomp.padded.jffs2
./fruits.new.be.rtime.jffs2
./fruits.new.le.lzo.jffs2
./fruits.new.le.rtime.jffs2
./fruits.new.le.nocomp.padded.jffs2
./fruits.new.be.rtime.padded.jffs2
./fruits.new.be.lzo.jffs2
./fruits.new.be.zlib.jffs2
./fruits.new.le.zlib.padded.jffs2
./fruits.new.be.lzo.padded.jffs2
./fruits.new.le.lzo.padded.jffs2
./fruits.new.be.nocomp.jffs2
./fruits.new.le.zlib.jffs2
./fruits.new.le.rtime.padded.jffs2
./fruits.new.le.nocomp.jffs2
```