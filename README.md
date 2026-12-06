# Vistodajw apps

Home Assistant app repository for my personal build of the Vistoda Blink engine.
Add `https://github.com/joinwind/vistodajw-addons` under Settings → Apps → Store → Repositories.

The image is built from the `dev/engine-image` branch of https://github.com/joinwind/vistoda-blink
(`ha-dev/config.yaml` holds the version). To release a new engine: raise the version there, push,
wait for the build, then raise `version` in `vistodajw_blink_engine/config.yaml` here.
