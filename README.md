# Back-End
in which i am  add a some   data like how to connect the backend with frontend  
## import the axios
this axios can used to conect the back end json file on forntend 
```
npm i axios
````
## add the procy 
To add a proxy in Vite, you need to configure it within your vite.config.js (or vite.config.ts) file. This is done within the server object's proxy property.
Here's a breakdown of how to set up a basic proxy: 

  Open your vite.config.js (or vite.config.ts) file.
  Add or modify the server object and its proxy property.

```
 server: {
    proxy: {
      '/api': 'http://localhost:3000',
    },
  },
```
