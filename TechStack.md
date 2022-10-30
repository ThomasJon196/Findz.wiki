## Resources


[Converting a Three.js scene to AR using WebXR](https://www.youtube.com/watch?v=BlBj2KgHmoM) 5min

[WebXR with AR.js & Firebase](https://arvrjourney.com/xr-tutorial-how-to-build-a-webxr-with-angular-js-ar-js-and-a-frame-js-4ca432038bc2)

[additional Resource: AR with WebXR](https://codelabs.developers.google.com/ar-with-webxr#0)

Hosting application: [Firebase](https://firebase.google.com/) - backend as a service.

[AR.js guide](https://3sidedcube.com/en-us/ar-js-a-guide-to-developing-an-augmented-reality-web-app/#:~:text=it%20used%20for%3F-,AR.,create%20more%20innovative%20digital%20experiences.)

## ARCore / WebXR Device API (Google)

  - Identify output devices
  - Translate device movement into usable vectors for application
  - Render 3D scenes to devices at appropriate frame rate
  - WebXR ->  WebApp; ARCore -> Android APP

Getting Started [WebXR application](https://developers.google.com/ar/develop/webxr/hello-webxr)



First the steps below have to be completed:

### Browser support: [Check](https://caniuse.com/?search=WebXR)

### Phone preparation

- [ ] Check if phone is supported: [Supported devices](https://developers.google.com/ar/devices)

- [ ] Enable developer mode & debugging via USB [here](https://developer.android.com/studio/debug/dev-options) 
  - additional options include adding dev-tools to phone homescreen. You may want to disable dev mode in some situations.

- [ ] [Remote debugging setup](https://developer.chrome.com/docs/devtools/remote-debugging/)
  - Access phone via chrome-devtools. (Opening websites/ inspect/ debug)
  - Link `chrome://inspect/#devices`
  - Configure port mapping so that the application server port is mapped to mobile localhost-port
### Host requirements

- [ ] Set up [port forwarding](https://developer.chrome.com/docs/devtools/remote-debugging/local-server/#port-forwarding) for phone: [WebXR requirements](https://developers.google.com/ar/develop/webxr/requirements)
  - required if no public dev-server available. (either TLS secured connection (https:) or localhost.) localhost requires port forwarding through USB.

- [ ] Run local server on connected port
  - VSCode LiveServer simplest solution.
  - Apache/ NGINX

## Notes

- Phone does not display block... try tomorrow



### Additional 

- Create QR-Codes for easy to distribute URL's