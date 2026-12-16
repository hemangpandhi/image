# LocalTriage image (temporary upload)

Docker image of LocalTriageAgent, release `20261216-public`. The files are attached to the release
`v20261216-public` of this repository. The image is split in two parts because of the upload size limit.

## Download and load

Download all files of the release into one folder, then:

```bash
sha256sum -c localtriage-20261216-public.parts.sha256
cat localtriage-20261216-public.tar.part-* > localtriage-20261216-public.tar
sha256sum -c localtriage-20261216-public.tar.sha256
sha256sum -c localtriage-20261216-public-host-scripts.tar.gz.sha256
docker load -i localtriage-20261216-public.tar
tar -xzf localtriage-20261216-public-host-scripts.tar.gz -C /opt
```

Start it with `IMAGE=localtriage:20261216-public deploy/docker/run.sh` from the unpacked scripts folder.
Models, source trees and configuration are not part of the image.
