# Documentation: PWA service workers and offline requirement

To convert a website into a PWA, 4 requirements are needed:
* A service worker
* A Web App Manifest (manifest.json)
* HTTPS
* Icons

## SERVICE WORKER
### Description
A service worker is the core of making a Progressive Web App. It is a programmable network proxy that lets you control how network requests from your pages are handled. It enables fast loading, offline access, application updates, push notifications, and many more. The service worker being used for the PWA development of the Graduates Portal will be implemented using Angular’s pre-existing service worker functionality.

### HTTPS
The HTTPS protocol is required to register the service worker, because it can only run over HTTPS. Localhost is the only exception. HTTPS is also needed by the service worker for security reasons

### Adding the service worker
The following command line will add the service worker to an existing Angular project
`ng add @angular/pwa --project *project-name*`
This will generate ngsw.json and ngsw-config.json

### Components
The following components will be generated automatically with the service worker
* ngsw-config.json: Contains all the information about what the service worker should cache and how the cache is updated. Generated with some default information but can be edited.

* ngsw.json
Generated from the ngsw-config.json and is downloaded by the end user. Renaming this file can be used to remove the service worker.	

https://angular.io/guide/service-worker-config

### Error Handling
It is important to note that for the service worker to be registered, the app must be stable, i.e., no constant polling must occur. Unrecoverable states may also need to be handled.

### Updates
Updates to the application will be automatically downloaded and handled by the service worker, even if only a single file is modified. The service worker can check for any updates done on request during certain intervals, repeatedly. Forced update activation is handled by the service worker. If an update is available, the user is notified using the service worker notifications.
If the resourceOutputPath or the assets path is modified, ngsw-config.json must be updated manually to reflect this.
The method for updating the cache is specified in ngsw-config.json

### Push notifications
The service worker can be given the responsibility for push notifications.
The library _SwPush_ is used from the _@angular/service-worker package._

### Bypassing the service worker
Using _Ngsw-bypass_ as a request header will allow a request to bypass the service worker.

## WEB APP MANIFEST
Provides information about a web application in a JSON text file, necessary for the web app to be downloaded and be presented to the user similarly to a native app (e.g., be installed on the home screen of a device, providing users with quicker access and a richer experience). It includes the app name, the icons the app should use, and the URL that should be opened when the app is launched.


## OFFLINE REQUIREMENTS: STORAGE OPTIONS

### Web storage
Web storage can be used to store small amounts of data to provide a better offline experience for your users. 
There are two types of Web Storage: localStorage and sessionStorage. Each type of Web Storage is maintained as a separate data store that's isolated to the domain that created it.
* SessionStorage persists only for the duration of the browsing session. For example, while the browser is open, which includes refresh and restores.
* LocalStorage persists until the data is removed by the code, the user, or the browser. For example, when there is limited storage available.

Session storage and local storage is not usually considered when implementing the offline functionality of a PWA since they are synchronous and usually block the main thread, storage capacity is between 5-10 MBs and it is not accessible through service workers.

### Cache
Cache API is a system for storing and retrieving network requests and their corresponding responses. Can be used to provide access to managed cached resources. Cache API is used within the context of a Service Worker. The Service Worker checks to see whether the file already exists in any cache, by using the match() method:
* If the request exists in the cache, that cached result is returned.
* If the request doesn't exist in the cache, a new fetch for that resource is run, a copy of the response is cached for later, and the response is returned.
* If the fetch fails because the network is unavailable, the offline page is returned from the cache.

This method is ideal for storing dynamic data. We can manipulate and check properties such as setting the amount of assets to cache, and old cache can be compared to new cache to decide on whether to update the cache. For this caching method to always work, the "Cache-Control Header" must be configured on the web server to set the max-age of the cache.

However, static data such as the company logo can be **precached**. Precaching refers to software that downloads data ahead of time in anticipation of its use. Cached data can be stored in the ngsw-conf.json. They will be added under the "assetsGroup" array in the JSON file. Using a service worker to provide precaching lets you intercept network requests and deliver responses directly from a local cache instead of retrieving them from the network.

![image](https://user-images.githubusercontent.com/93667417/159955930-49d8921b-a86e-489f-84e6-7f15ef900d82.png)
 
The Angular “assetsGroup” also consists of: 

  **installMode**: determines how these resources are initially cached. 
 * Prefetch: tells the Angular service worker to fetch every single listed resource while it's caching the current version of the application. This is done to decrease the time waiting for that resource and ensures that resources are available whenever they are requested, even when the browser is offline.
 * Lazy: only caches resources for which it is receives requests. This type of caching is more likely to be used for images of different resolutions, so the service worker only caches the correct assets for the screen and orientation. 

 **updateMode**:  determines the caching behaviour, for resources already in the cache, when a new version of the application is discovered. 
 * Prefetch: tells the service worker to download and cache the changed resources immediately.
 * Lazy: treats them as unrequested and waits until they're requested again before updating them. An updateMode of lazy is only valid if the installMode is also lazy.

![image](https://user-images.githubusercontent.com/93667417/159955626-4e6153a8-f8e7-415f-9f13-6034e2522e34.png)


Caching strategies:
* Cache first, Network fallback: can be used when dealing with remote resources that are very unlikely to change, such as static images.    
* Network first, Cache fallback: Use this when data must be as fresh as possible, such as a real-time API response, but you still want to display something as a fallback when the network is unavailable
* Stale while revalidate: It is a common strategy where having the most up-to-date resource is not vital to the application. It follows this approach:
  1.	Try to fetch from the network first.
  2.	If the network request does not complete after 0ms (that is, immediately), fall back to the cache (ignoring cache age).
  3.	Once the network request completes, update the cache for future requests.
  4.	If the resource does not exist in the cache, wait for the network request anyway.
* Network only: This can be used when only fresh data can be displayed on your site.
* Cache only: data is cached during the install event so that you can depend on the information being there. This can be useful if you have your own precaching step.

In terms of a PWA, stale while revalidate appears to be the most efficient solution because it allows you to respond to the request as quickly as possible with a cached response if available, falling back to the network request if it’s not cached. The network request is then used to update the cache.
 
`Cache-Control: max-age=604800, stale-while-revalidate=86400`

### IndexedDB
This is an API for storing structured data. It is used for storing a significant amount of structured data on the client, or binary data, such as encrypted media objects. Similar to the Cache API, it's also asynchronous. This means you can use it in the main thread, or with Web Workers such as Service Workers. 
Cache API and IndexedDB are the most favourable for a PWA because they are accessible through service workers, and they are asynchronous.

### Caching GraphQL APIs
Another method to make content available offline is by caching the API requests and responds. APIs in the Graduates Portal are built using GraphQL. The client side of the GraphQL needs to be cached as we need the requests and responds to be stored locally. This can be done using the @apollo/client and from it the InMemoryCache library. What it does is it:
* generates a unique ID for every identifiable object included in the response
* stores the object by ID
* merges objects with same ID
* fields that appear in only the existing object or only the incoming object are preserved
 
![image](https://user-images.githubusercontent.com/93667417/159955216-0dad9afc-4af1-4c81-8d12-0c47a8e3c87a.png)


This method can be used alongside the service worker. In the ngsw-conf.json, the pages to be viewed offline can be added under the dataGroup array. In these pages to be viewed offline, if an API must be queried, the Stale While Revalidate cache method will be used. The cache will be fetched first before network is consulted. This will ensure that even offline, previously viewed dynamic resources will be visible.

## Activity Diagram
![image](https://user-images.githubusercontent.com/93667417/159956009-dcce8454-1794-4c8d-b0ec-fe94fce606ed.png)


RESOURCES

https://medium.com/samsung-internet-dev/pwa-series-service-workers-the-basics-about-offline-a6e8f1d92dfd    
https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API  
https://medium.com/animall-engineering/best-caching-strategies-progressive-web-app-pwa-c610d65b2009  
https://angular.io/guide/service-worker-config  
https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control  
https://web.dev/add-manifest/  
https://docs.microsoft.com/en-us/microsoft-edge/progressive-web-apps-chromium/how-to/offline  
https://daily.dev/blog/caching-in-graphql  


