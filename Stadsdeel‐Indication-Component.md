# Multiple tests
Below you'll see the contents of this page:
- [Accessibility test and Progressive Enhancement test](https://github.com/fdnd-agency/buurtcampuskrant/wiki/Stadsdeel%E2%80%90Indication-Component#accessibility-and-progressive-enhancement-test)
- [Performance test](https://github.com/fdnd-agency/buurtcampuskrant/wiki/Stadsdeel%E2%80%90Indication-Component#performance-test)
- [Responsive Design test](https://github.com/fdnd-agency/buurtcampuskrant/wiki/Stadsdeel%E2%80%90Indication-Component/_edit#responsive-test)
- [Device test](https://github.com/fdnd-agency/buurtcampuskrant/wiki/Stadsdeel%E2%80%90Indication-Component#device-test)
- [Browser test](https://github.com/fdnd-agency/buurtcampuskrant/wiki/Stadsdeel%E2%80%90Indication-Component#browser-test)

## Accessibility and Progressive Enhancement test
I did a tab key tests and I'm able to navigate. Even when CSS and JavaScript doesn't work:

### No JavaScript:   
<img width="727" height="170" alt="image" src="https://github.com/user-attachments/assets/ab204452-5e28-4558-9c7f-00eecb454bf8" />
<img width="727" height="170" alt="image" src="https://github.com/user-attachments/assets/39d1d3d0-8fa4-43d1-a7ff-41f0b9899394" />
<img width="727" height="170" alt="image" src="https://github.com/user-attachments/assets/ad488acd-b04d-4b22-b355-09fcb52c2779" />
<img width="727" height="170" alt="image" src="https://github.com/user-attachments/assets/682b50d5-d3eb-4c7a-9c29-8637e2236bd4" />
<img width="727" height="170" alt="image" src="https://github.com/user-attachments/assets/c0656cb6-22c3-4458-b347-e802bdc5b6fd" />
<img width="727" height="170" alt="image" src="https://github.com/user-attachments/assets/03ddb1f1-abe7-4a9e-bedb-db1a772ef57d" />
<img width="727" height="170" alt="image" src="https://github.com/user-attachments/assets/f2bcf92c-f585-4c5e-ac87-f2ac0ba6d13c" />


### No CSS and JavaScript:   
<img width="727" height="237" alt="image" src="https://github.com/user-attachments/assets/4c9e37f3-fadf-443a-b057-d3d16de9e860" />
<img width="727" height="237" alt="image" src="https://github.com/user-attachments/assets/e60cc38a-c13a-46a2-ac69-e3b302f4313e" />
<img width="727" height="237" alt="image" src="https://github.com/user-attachments/assets/497b5d00-805a-4d2e-8eb8-1b18a85da139" />
<img width="727" height="237" alt="image" src="https://github.com/user-attachments/assets/cd272f53-33cc-48b3-8a64-92108609d9ff" />
<img width="727" height="237" alt="image" src="https://github.com/user-attachments/assets/4f30c7ab-e14f-49dc-8799-f16971157b96" />
<img width="727" height="237" alt="image" src="https://github.com/user-attachments/assets/d106b131-082b-4994-a161-96d91ef0b0c3" />




## Performance test

### Desktop
I did a Performance test on Desktop:    
<img width="794" height="583" alt="image" src="https://github.com/user-attachments/assets/9ef67cd4-ff34-48fb-b092-90717af36df4" />

What came out of the results is:   
<img width="551" height="777" alt="image" src="https://github.com/user-attachments/assets/3cc27969-fef2-44aa-9ca6-6d28538cd9a2" />   
<img width="551" height="777" alt="image" src="https://github.com/user-attachments/assets/b71609e8-2090-4a84-89c7-4aca969ae75f" />  
<img width="551" height="777" alt="image" src="https://github.com/user-attachments/assets/212a4f68-c7ac-4001-84e4-867cfac0f14d" />   
<img width="551" height="777" alt="image" src="https://github.com/user-attachments/assets/108d6338-71b6-473d-8261-740d43c4b317" />   

So, I looked at the LCP first:   
<img width="551" height="777" alt="image" src="https://github.com/user-attachments/assets/3cc27969-fef2-44aa-9ca6-6d28538cd9a2" />
    
Looked up the [LCP Detection](https://developer.chrome.com/docs/performance/insights/lcp-discovery?utm_source=lighthouse&utm_medium=devtools&hl=nl): 
I added this line in my code:
```
fetchpriority="high"
```
```html
<img src={Moestuin} width="150" height="150" alt="moestuin tekening" fetchpriority="high" />
```

The LCP went down by a 0.3 millisecond.  
<img width="551" height="777" alt="image" src="https://github.com/user-attachments/assets/d7c2f7df-5fee-49de-bc7a-8b1f5a60f850" />
   
Then i decided to try something else.
I've run this command to test the production:
```
npm run build
npm run preview
```
   
Now I'm getting this result:   
<img width="547" height="777" alt="image" src="https://github.com/user-attachments/assets/8d41cd0e-bd77-4be1-9bbd-ee687c60c1b7" />   
<img width="547" height="777" alt="image" src="https://github.com/user-attachments/assets/34554775-3f1e-443d-b1e9-5b6ca0776d6d" />  
<img width="547" height="777" alt="image" src="https://github.com/user-attachments/assets/98c11b72-3436-418f-9d7f-6e40872ae73d" />   

### Mobile
Mobile performance isn't doing well:   
<img width="547" height="810" alt="image" src="https://github.com/user-attachments/assets/52f20b7a-8608-465c-bed4-9056e6f30a6c" />
<img width="547" height="810" alt="image" src="https://github.com/user-attachments/assets/56d65ba0-5974-4249-9141-466df6f9002e" />   
   
Until I've discovered how to render Javascript in lesser time, I can't do much about it, yet.   

So I fixed tiny fixes like the SEO and Accessibility by adding a `<title>` and `<meta description>` which brought these results:
Desktop:  
<img width="547" height="810" alt="image" src="https://github.com/user-attachments/assets/a0710a80-377c-4a83-8326-530435040b5f" />
   
Mobile:   
<img width="547" height="810" alt="image" src="https://github.com/user-attachments/assets/5a5933af-abaa-4128-886d-f16bf9ce89d0" />
   
   
## Responsive test

It looks like this from desktop to Mobile:   
<img width="610,5" height="102" alt="image" src="https://github.com/user-attachments/assets/322c1ccd-4290-4382-86f8-a625c0d05d7b" />   
<img width="455" height="100" alt="image" src="https://github.com/user-attachments/assets/5f6dd68f-d166-4b02-add7-3e82350aa97e" />   
<img width="393,5" height="100" alt="image" src="https://github.com/user-attachments/assets/4649468f-7820-4aad-9240-10ade5c2695c" />   
<img width="348" height="100" alt="image" src="https://github.com/user-attachments/assets/b6bec704-97cf-48ff-8556-43b506a8cb9f" />   
<img width="333,5" height="151,5" alt="image" src="https://github.com/user-attachments/assets/f597903e-ee62-418d-aa6b-9e48f041d378" />   
<img width="262" height="151,5" alt="image" src="https://github.com/user-attachments/assets/3fd39981-eaa3-4dcb-ab33-ac23e34977a4" />   
<img width="183" height="151,5" alt="image" src="https://github.com/user-attachments/assets/2c1d0b79-2f8e-426f-8b53-4d9f76646ae4" />   



## Device test
I did a device test and, God, I don't know if I like it or not. But I do think I need to think of a different design composition/layout.   
I've made a live link to test it on mobile: [Stadsdeel-indication-component link](https://stadsdeel-indication-component.netlify.app/)

It looks like this per districts:   
<img width="236,5" height="512" alt="image" src="https://github.com/user-attachments/assets/589d532c-b2ef-4138-ad9c-ec018836b673" />
<img width="236,5" height="512" alt="image" src="https://github.com/user-attachments/assets/da305e2b-1341-47c7-b313-c572b4e9f0e2" />
<img width="236,5" height="512" alt="image" src="https://github.com/user-attachments/assets/e5d21dbc-16d5-4d56-97c1-c1f12f55cca0" />
   
   
## Browser test

### Safari
The hover css feature works but what doesn't work is `tab` navigation:   
<img width="532" height="112,5" alt="image" src="https://github.com/user-attachments/assets/442a8039-688e-422f-874f-b8ba78bc6466" />
<img width="532" height="112,5" alt="image" src="https://github.com/user-attachments/assets/26394cb7-a4f9-4d98-8a1c-3341b37fc0e0" />

### Firefox
Hover doesn't work and I think it is because of the nesting or because of my settings:   
<img width="675" height="142" alt="image" src="https://github.com/user-attachments/assets/47392625-247c-45ea-8559-a3bcc1da1580" />
