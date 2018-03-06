Welcome to the BitcoinArmory wiki!

The following is a list of enhancements I'd like to make as time allows. As necessary, I'll link in new pages with more info.

- Add Bitcoin Core-like support for cross-compiling via Autotools, MinGW, etc. The addition of Autotools in 0.96 is the first step to making this happen.
- Add Gitian support.
- Replace [Crypto++](https://cryptopp.com/) with [libbtc](https://github.com/libbtc/libbtc) and, if necessary, [standalone crypto-related files from Core](https://github.com/bitcoin/bitcoin/tree/master/src/crypto).
- Replace [FCGI](https://github.com/goatpig/libfcgi) with [WebSocket](https://en.wikipedia.org/wiki/WebSocket). There are a lot of nuances here that need to be picked apart.
- Enhance Windows build documentation (and hopefully remove Visual Studio compatibility!).
- Add support for [valgrind](http://valgrind.org/).
- Add [C++ shadow warning](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html) (-Wshadow) support. A [PR](https://github.com/goatpig/BitcoinArmory/pull/149) has been written but this really needs an extra push.
- Make [C++ warnings errors](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html) (-Werror), with the option of disabling the flag for third party libraries. Currently in the [same PR](https://github.com/goatpig/BitcoinArmory/pull/149) as shadow warnings.
- Add [Travis](https://travis-ci.org/) support.
- Double check Autotools packaging and such.
- Fix all other warnings in the C++ code.
- Consider adding C++14 support in 2019, when Ubuntu 14.04 is no longer supported.
- Add Python 3 support. A [branch](https://github.com/goatpig/BitcoinArmory/tree/py3/) exists, where intermittent work is ongoing. Current PRs include [making the transition smoother](https://github.com/goatpig/BitcoinArmory/pull/427).
- Move to Qt 5. The move is inherently tied to the Python 3 migration. Current PRs include [migrating from PyQt4 to PyQt5](https://github.com/goatpig/BitcoinArmory/pull/429).
- Update [copyright dates](https://github.com/goatpig/BitcoinArmory/pull/436). A script to automate the process would be ideal.
- Make the macOS build system more standalone in nature, such that it can use libraries installed by [brew](). Because this is a major shift, the idea is to tie it into the Python 3 migration. [This PR](https://github.com/goatpig/BitcoinArmory/pull/403) is where it's currently being tracked.
- Better build documentation in general.
- Better ArmoryDB documentation. Current PRs include [a README](https://github.com/goatpig/BitcoinArmory/pull/441).
- Log cleanup. There are currently two PRs [here](https://github.com/goatpig/BitcoinArmory/pull/442) and [here](https://github.com/goatpig/BitcoinArmory/pull/448) currently exists.