# In-place (`ln_s`) import with OMERO

In-place import registers images in OMERO by **symlinking** to the original files
instead of copying them into `/OMERO`. Useful for large datasets (e.g. an
omero-cli-transfer pack) where you don't want to duplicate gigabytes of pixel data.

## Why it must run *inside* the omero-server container

`ln_s` import creates symlinks in `ManagedRepository` whose targets are the
**absolute source paths**, which the server later dereferences to read pixels. So the
importing process must see both:

- `/OMERO/ManagedRepository` at the server's path (only true inside the container), and
- the source files at the **same absolute path** the server will use.

Running the host CLI against `localhost:4064` cannot satisfy this — the host can't see
`/OMERO` at the server's path. Run the import inside `omero-iscc-omero-server-1`.

## One-time setup (already wired into this repo)

1. **Source data mounted read-only at an identical absolute path** — see the
   `/data/biocodes-storage/data:/data/biocodes-storage/data:ro` mount in
   `compose.omero.yaml`. `:ro` protects originals from modification/deletion.
2. **`omero-cli-transfer` baked into the server image** — see `Dockerfile.omero-server`
   (only needed for `omero transfer unpack`; plain `omero import` is already present).

Apply changes with:

```bash
sudo docker compose -f compose.omero.yaml up -d --build omero-server
```

> Requirements: source files must be readable by the server user (`uid 1000`), i.e.
> world-readable (`644` files / `755` dirs) or owned/group-shared with `uid 1000`.

## Importing

The `omero` CLI lives in the server venv and needs `OMERODIR`, so invoke it as:

```bash
sudo docker exec -u omero-server omero-iscc-omero-server-1 bash -lc '
  export OMERODIR=/opt/omero/server/OMERO.server
  O=/opt/omero/server/venv3/bin/omero
  $O login root@localhost:4064 -w omero

  # A) plain in-place import of image files:
  $O import --transfer=ln_s /data/biocodes-storage/data/<your_files>

  # B) in-place unpack of an omero-cli-transfer pack (recreates plates/links/annotations):
  $O transfer unpack --folder --ln_s_import /data/biocodes-storage/data/<pack_folder>
'
```

- `--folder` = path is an already-unpacked pack (a folder with `transfer.xml` + data tree).
- `--ln_s_import` = use `--transfer=ln_s` (in-place).
- Add `--skip checksum` to speed up very large imports.

## Verify

```bash
sudo docker exec omero-iscc-omero-server-1 bash -lc '
  echo -n "symlinks: "; find /OMERO/ManagedRepository -type l | wc -l
  echo -n "broken:   "; find /OMERO/ManagedRepository -xtype l | wc -l   # must be 0
'
```

Then open an image in OMERO.web (http://localhost:4080) to confirm pixels render.

## ⚠️ Caveats

- **No copy is kept.** Deleting, moving, or unmounting the source breaks every imported
  image. Keep the source on permanent, backed-up storage, and keep the `:ro` bind mount
  in place for the life of the data.
- The mounted source path must never change — the symlink targets are absolute.
