# LWF for HTML5
## Setup
1. Move to proper folder.
2. Clone lwf repository
```
git clone git@github.com:gree/lwf.git
```
3. Clone lwf-demo repository
```
git clone git@github.com:gree/lwf-demo.git
```
4. Set up is completed
```
MyFolder $: ls
lwf lwf-demo
```

## Convert all Flash contents with latest swf2lwf converter.
1. Move to "flash" folder. There are no "*.lwfdata".
```
MyFolder $: cd lwf-demo/flash/
MyFolder $: ls
batch_convert.sh gree_logo.fla gree_logo.swf
```
2. Execute batch convert shell script.
```
MyFolder $: sh batch-convert.sh
```
3. Convert completed. "*.lwfdata" will be generated.
```
MyFolder $: ls
gree_logo.fla gree_logo.swf gree_logo.lwfdata
```
## Launch Web server

## Play examples.