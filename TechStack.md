## Resources

[Converting a Three.js scene to AR using WebXR](https://www.youtube.com/watch?v=BlBj2KgHmoM) 5min


## ARCore / WebXR (Google)

1. Check if phone is supported: [Supported devices](https://developers.google.com/ar/devices)

2. Set up port forwarding for phone: [WebXR requirements](https://developers.google.com/ar/develop/webxr/requirements)
  - required if no public dev-server available. (either TLS secured connection (https:) or localhost.) localhost requires port forwarding through USB.


### Phone preparation

- [ ] Enable developer mode & debugging via USB [here](https://developer.android.com/studio/debug/dev-options) 
  - additional options include adding dev-tools to phone homescreen. You may want to disable dev mode in some situations.

- [ ] [Remote debugging setup](https://developer.chrome.com/docs/devtools/remote-debugging/)
  - Access phone via chrome-devtools. (Opening websites/ inspect/ debug)
  - Link `chrome://inspect/#devices`


### Additional 

- Create QR-Codes for easy to distribute URL's