# pyscrypt-blood: a port of the Python library pyscrypt in Blood

pyscrypt-blood is an independent port of part of the Python library [pyscrypt](https://github.com/ricmoo/pyscrypt) 1.6.2 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: the scrypt function, which turns a password into a key. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/encoding.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`hash`

**Limits:** **Not audited and not constant-time: do not use it for real secrets.** The encrypted file format (`ScryptFile`) and `aesctr` are missing. At most 2 GB of memory. Python's own `hashlib.scrypt` does the same and runs in C.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/pyscrypt-blood.git
cd pyscrypt-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("pyscrypt")
```

## Tests

3 tests in Blood, and 115 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| One key with N=128, r=8 | 130 | 0.279 | 466 times faster |
| Smallest settings, N=2, r=1 | 0.316 | 0.00517 | 61 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can pyscrypt-blood replace the Python library pyscrypt?

Only for the part it covers: `hash`. **Not audited and not constant-time: do not use it for real secrets.** The encrypted file format (`ScryptFile`) and `aesctr` are missing. At most 2 GB of memory. Python's own `hashlib.scrypt` does the same and runs in C. For input it does not cover it stops with an error. You build it yourself, and importing pyscrypt still loads the original.

### Is pyscrypt-blood faster than pyscrypt?

In the main task (One key with N=128, r=8) this project measured 130 ms for the original and 0.279 ms for the Blood version, which is 466 times faster. No measured task was slower.

### Does pyscrypt-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
