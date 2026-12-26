# Installation

## Via CPAN

The easiest way to install Qiime2::Artifact is via CPAN:

```bash
cpan Qiime2::Artifact
```

or using `cpanm`:

```bash
cpanm Qiime2::Artifact
```

## Manual Installation

You can also install manually from the source:

```bash
perl Makefile.PL
make
make test
make install
```

## From GitHub

To install the latest development version:

```bash
git clone https://github.com/telatin/qiime2tools.git
cd qiime2tools
dzil install
```

## Requirements

### System Requirements

- **Perl**: Version 5.14 or later

### Perl Module Dependencies

The following Perl modules are required:

- `Carp` (1.2+)
- `Cwd` (3.31+)
- `Term::ANSIColor` (3.00+)
- `YAML::PP` (v0.39.0 or later)
- `IO::Uncompress::Unzip` (core, 0+)
- `File::Basename` (2.82+)
- `autodie` (2.10+)
- `Data::Dumper` (2.1+)
- `FindBin` (1.3+)

### Optional Dependencies

- `biom` tool - For automatic BIOM to TSV conversion with qzoom

## Verifying Installation

After installation, verify that the module is working:

```bash
perl -MQiime2::Artifact -e 'print "Qiime2::Artifact version: $Qiime2::Artifact::VERSION\n"'
```

To verify the command-line tool:

```bash
qzoom --version
```

## Troubleshooting

### YAML::PP Version Issues

This module requires YAML::PP v0.39.0 or later, which supports unknown YAML tags (such as `!ref` and `!cite`) used in QIIME 2 provenance files. Install with:

```bash
cpanm YAML::PP
```
