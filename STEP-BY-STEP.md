$root_dir/tools/update-node.sh
export PATH="$root_dir/cache/npm/node_global/bin:$root_dir/node/bin:$PATH"
npm install node-gyp nw-gyp -g

node "$root_dir/tools/update-nwjs-node"

node "$root_dir/tools/update-wechat-devtools-node" $TARGET_VERSION $@

fixes

no menu bar:
fix:
in package.json, move 
--harmony-weak-refs
--mixed-context
to chromium-args

no devtools, no rendering of page


notice "Patching wechat-devtools package name"
  "$root_dir/tools/fix-package-name.js"

  notice "Patching wechat-devtools editor selection autocopy"
  "$root_dir/tools/fix-selection-copy-node"

  notice "Patching wechat-devtools CLI supports"
  "$root_dir/tools/fix-cli.sh"

  notice "Patching wechat-devtools core.wxvpkg"
  "$root_dir/tools/fix-core.sh"

  notice "Rebuilding wechat-devtools node modules"
  nwjsConfig=`cat "$root_dir/conf/nwjs.json" | grep -m 1 -Eo "version\": \"[0-9]{1}\.[0-9]{2}\.[0-9]+"`
  nwjs_version="${nwjsConfig/version\": \"/}"
  "$root_dir/tools/rebuild-node-modules.sh" "$nwjs_version"

patchings
notice "Patching wechat-devtools"
  "$root_dir/tools/fix-menu.sh"

notice "Patching Other"
  "$root_dir/tools/fix-other.sh"
