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

## with v0.55
no devtools, no rendering of page
<img width="1006" alt="Screenshot 2024-03-20 at 5 18 39 PM" src="https://github.com/Suuuuuzy/wechat-web-devtools-linux/assets/37547112/62f39e6c-cf9e-4883-83cc-c3a64e642771">


<img width="787" alt="Screenshot 2024-03-20 at 5 19 44 PM" src="https://github.com/Suuuuuzy/wechat-web-devtools-linux/assets/37547112/92465f49-8828-49d2-a180-acac19aadd41">

## with jianjianwjs
no menu bar

https://github.com/msojocs/wechat-web-devtools-linux/wiki/4-%E4%BF%AE%E6%AD%A3%E7%95%8C%E9%9D%A2%E7%A9%BA%E7%99%BD
might be helpful.

<img width="790" alt="Screenshot 2024-03-21 at 2 18 07 PM" src="https://github.com/Suuuuuzy/wechat-web-devtools-linux/assets/37547112/0db125fc-7cf7-4ca0-94d4-d9ae9f64f8fd">

Why is SetKey only defined in OS_MAC???
and why it exists??

<img width="789" alt="Screenshot 2024-03-21 at 3 52 39 PM" src="https://github.com/Suuuuuzy/wechat-web-devtools-linux/assets/37547112/77400e75-a2fc-42af-98d7-dd03db13be90">

<img width="910" alt="Screenshot 2024-03-21 at 2 15 46 PM" src="https://github.com/Suuuuuzy/wechat-web-devtools-linux/assets/37547112/37036f1d-6a24-4323-a760-94fcd1500e09">

rsync jianjianwjs into wechat

```
./tools/customize_nwjs
```

now can show the menu bar, but crashes after some time.

<img width="764" alt="Screenshot 2024-03-21 at 9 19 27 PM" src="https://github.com/Suuuuuzy/wechat-web-devtools-linux/assets/37547112/98f54e38-6256-43d8-8f4b-aa16ba5781a6">

taint tracking of IntoTwoByte not correctly implemented!

header issue?

<img width="774" alt="Screenshot 2024-03-21 at 10 04 09 PM" src="https://github.com/Suuuuuzy/wechat-web-devtools-linux/assets/37547112/52836944-7934-4a8f-84bc-bb46c498de43">


URL issue?

<img width="766" alt="Screenshot 2024-03-21 at 9 41 03 PM" src="https://github.com/Suuuuuzy/wechat-web-devtools-linux/assets/37547112/e58086a3-b598-4024-8fc4-24eb71a1b71c">

font issue?

<img width="774" alt="Screenshot 2024-03-21 at 9 40 03 PM" src="https://github.com/Suuuuuzy/wechat-web-devtools-linux/assets/37547112/7cdf6bca-6a5a-4158-b618-8e9eb891a183">

try to print out the URL of the font to see.

something similar to this:

https://github.com/msojocs/wechat-web-devtools-linux/wiki/4-%E4%BF%AE%E6%AD%A3%E7%95%8C%E9%9D%A2%E7%A9%BA%E7%99%BD#spdlog%E6%A8%A1%E5%9D%97

<img width="937" alt="Screenshot 2024-03-21 at 10 08 13 PM" src="https://github.com/Suuuuuzy/wechat-web-devtools-linux/assets/37547112/ec420d6c-6464-467d-8ec9-baf9b1439144">

devtools is not loaded properly

## with purenwjs55
aw, snap!

<img width="800" alt="Screenshot 2024-03-20 at 9 33 51 PM" src="https://github.com/Suuuuuzy/wechat-web-devtools-linux/assets/37547112/9d1ff1a3-c250-4096-a64b-b32a1fbd047a">

some other issues are related to node_module versions

<img width="797" alt="Screenshot 2024-03-20 at 9 35 16 PM" src="https://github.com/Suuuuuzy/wechat-web-devtools-linux/assets/37547112/d618ca49-b5d6-4361-a282-176126f28369">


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
