# robotstxt-benchmark-data

Benchmark data for [robotstxt](https://github.com/nzrsky/robotstxt) parser.

## Contents

- `robots_all.bin.gz` — gzipped binary file containing ~6800 real-world robots.txt files

## Format

The binary file contains length-prefixed records:
- 4 bytes: little-endian uint32 length
- N bytes: robots.txt content

## Usage

```bash
# Download and extract
curl -L https://github.com/nzrsky/robotstxt-benchmark-data/raw/main/robots_all.bin.gz | gunzip > robots_all.bin

# Or clone
git clone https://github.com/nzrsky/robotstxt-benchmark-data
gunzip -k robotstxt-benchmark-data/robots_all.bin.gz
```

## License

Public domain data (robots.txt files are publicly accessible by design).
