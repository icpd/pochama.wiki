```sh
yapi cli tool

Usage:
  pochama yapi [flags]

Flags:
  -h, --help                 help for yapi
  -m, --merge string         sync model: normal (普通模式) , good (智能合并), merge (完全覆盖) (default "good")
      --printconfig          print config
  -n, --projectname string   project name
      --upload               upload swagger file to yapi

Global Flags:
  -d, --dir string   config file directory (default is $HOME/.config/pochama)
      --initconfig   create default config file only if the file does not exist
```

config example
```yaml
host: "http://apidoc.local.com"

projects:
  project1: "33b919cf8b9077f0c785fae0bd12d431d308111276bfba9454127f747ca5064a"
  project2: "a9da2a2d81efa0c0269f91f0dab3b6624f33873f9164f24dcfdf1cc50d4f8f5f"
```