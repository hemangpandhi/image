# LocalTriage image (temporary upload)

Docker image of LocalTriageAgent, release `20261218`. The files are attached to the release `v20261218` of this
repository. The image is split in two parts because of the upload size limit.

## Download and load

Download all files of the release into one folder, then:

```bash
sha256sum -c localtriage-20261218.parts.sha256
cat localtriage-20261218.tar.part-* > localtriage-20261218.tar
sha256sum -c localtriage-20261218.tar.sha256 localtriage-20261218-host-scripts.tar.gz.sha256
docker load -i localtriage-20261218.tar
tar -xzf localtriage-20261218-host-scripts.tar.gz -C /opt
```

Install the image and the host scripts together: older host scripts do not fit this image. Start it from the unpacked
scripts folder with `IMAGE=localtriage:20261218 deploy/triage.sh up` (`docs/UPGRADE.md` in that folder has the
full steps). Models, source trees and configuration are not part of the image.
