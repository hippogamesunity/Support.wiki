# FAQ
### No eyes in builds
Make sure you've set **Auto Graphic API** (Player Settings).

### No UI in builds
Make sure **Atlases/UI** is included in builds.

### Issues with Newtonsoft.Json
Make sure **Newtonsoft.Json.dll** is included in builds. Is this package is already included from Package Manager, simply exclude **Newtonsoft.Json.dll** from builds.

### Compatibility with LWRP (purple eyes)
After enabling LWRP you should fix all user shaders by replacing _"LightMode" = "ForwardBase"_ with _"RenderPipeline" = "LightweightPipeline"_ (update GrayPaint.shader). Refer to GrayPaintLWRP.shader (included, the same folder).