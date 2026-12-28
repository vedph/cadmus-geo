# Cadmus Geographic Parts

- parts:
  - [asserted locations](docs/asserted-locations.md)
  - [asserted toponyms](docs/asserted-toponyms.md)

This library contains some general purpose, minimalist geographic models for dealing with geographic location of Cadmus items.

The models are provided without Cadmus components services, as they are meant to be used as importable components for higher order models.

🐋 Before creating Docker images, ensure you have a buildx builder instance running that supports multi-arch and that you have run `buildnpub.ps1` publishing NuGet packages:

```sh
docker buildx create --use --name multi-arch-builder || docker buildx use multi-arch-builder
docker buildx inspect --bootstrap
```

Also, be sure to have run `buildnpub.ps1` for both local and remote NuGet feeds, so that the .NET CLI can restore all dependencies.

```sh
docker buildx build --platform linux/amd64,linux/arm64 -t vedph2020/cadmus-geo-api:1.0.3 -t vedph2020/cadmus-geo-api:latest --push .
```
