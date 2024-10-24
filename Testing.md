Build a local snapshot

```shell
make release-test
```

To use the built provider locally

```hcl
provider_installation {
  dev_overrides {
    "cobbler/cobbler" = "<path to git>/terraform-provider-cobbler/dist/terraform-provider-cobbler_linux_amd64_v1/"
  }
  direct {}
}
```