Reuse Statements:

1. ItemController.java: 
    *    verifyConfig()
        *    Reuse: lonelyTwitter 
            *    https://github.com/ssl0920/lonelyTwitter/commit/db9a6a55d6213405ec5274a97e04982975eac065
                *    Usage: Approved (from the CMPUT 301 labs) 
    *    addItem(), getItems()
        *    Reference: lonelyTwitter
            *    https://github.com/ssl0920/lonelyTwitter/commit/db9a6a55d6213405ec5274a97e04982975eac065
                *    Usage: Approved (from the CMPUT 301 labs)      
    *    getItems()
        *    Reference:                 
            *    http://stackoverflow.com/questions/23681478/multiple-wildcards-in-one-query-in-elasticsearch
                *    Usage: Approved (Open Source)      
            *    http://developer.android.com/reference/android/widget/SearchView.OnQueryTextListener.html#onQueryTextChange%28java.lang.String%29
                *    Usage: Approved (Open Source)      
            *    http://www.codota.com/android/scenarios/52fcbd6dda0a535f4ee25691/android.widget.SearchView?tag=dragonfly
                *    Usage: Approved (Open Source)      
            *    http://joelabrahamsson.com/elasticsearch-101/
                *    Usage: Approved (Open Source)      
            *    https://www.elastic.co/guide/en/elasticsearch/guide/1.x/_wildcard_and_regexp_queries.html
                *    Usage: Approved (Open Source)     

2. LocalStorageAwareAppCompatActivity.java: 
    *    isOnline()
        *    Reference: 
            *    http://stackoverflow.com/questions/1560788/how-to-check-internet-access-on-android-inetaddress-never-timeouts
                *    Usage: Approved (Open Source)
    *    loadUserFromFile(), saveToFile()
        *    Reuse: lonelyTwitter
            *    https://github.com/ssl0920/lonelyTwitter/commit/db9a6a55d6213405ec5274a97e04982975eac065
                *    Usage: Approved (from the CMPUT 301 labs)      
        *    Reference:                 
            *    http://www.tutorialspoint.com/java/java_generics.htm
                *    Usage: Approved (Open Source)   

3. LocalStorageAwareFragmentActivity.java: 
    *    isOnline()
        *    Reference: 
            *    http://stackoverflow.com/questions/1560788/how-to-check-internet-access-on-android-inetaddress-never-timeouts
                *    Usage: Approved (Open Source)
    *    loadUserFromFile(), saveToFile()
        *    Reuse: lonelyTwitter
            *    https://github.com/ssl0920/lonelyTwitter/commit/db9a6a55d6213405ec5274a97e04982975eac065
                *    Usage: Approved (from the CMPUT 301 labs)      
        *    Reference:                 
            *    http://www.tutorialspoint.com/java/java_generics.htm
                *    Usage: Approved (Open Source)   

4. Photo.java: 
    *    resizeImage()
        *    Reference: 
            *    http://developer.android.com/reference/android/graphics/Bitmap.html#getByteCount%28%29
                *    Usage: Approved (Open Source)

5. UserController.java:
    *    verifyConfig()
        *    Reuse: lonelyTwitter 
            *    https://github.com/ssl0920/lonelyTwitter/commit/db9a6a55d6213405ec5274a97e04982975eac065
                *    Usage: Approved (from the CMPUT 301 labs) 
    *    addUser(), getUser()
        *    Reference: lonelyTwitter
            *    https://github.com/ssl0920/lonelyTwitter/commit/db9a6a55d6213405ec5274a97e04982975eac065
                *    Usage: Approved (from the CMPUT 301 labs)            

6. ViewItem.java:
    *    onCreate(), onMapReady()
        *    Reference: 
            *    https://developers.google.com/maps/documentation/android-api/map
                *    Usage: Approved (Open Source) 
    *    setupNewMode(), setupEditMode()
        *    Reference: 
            *    http://developer.android.com/guide/topics/ui/notifiers/toasts.html
                *    Usage: Approved (Open Source)                
    *    selectImage()
        *    Reference: 
            *    http://www.theappguruz.com/blog/android-take-photo-camera-gallery-code-sample#sthash.pAYePD9s.dpuf
                *    Usage: Approved (Open Source)     
   *    onActivityResult
        *    Reference: 
            *    http://programmerguru.com/android-tutorial/how-to-pick-image-from-gallery/    
                *    Usage: Approved (Open Source)     

7. ViewItemsList.java:
    *    onCreate()
        *    Reference:
            *    http://stackoverflow.com/questions/10718789/how-to-press-back-button-in-android-programatically
                *    Usage: Approved (Open Source) 
            *    http://developer.android.com/guide/topics/ui/controls/spinner.html
                *    Usage: Approved (Open Source)                     

8. ViewLogin.java:
    *    onCreate()
        *    Reference:
            *    http://stackoverflow.com/questions/9863742/how-to-pass-an-arraylist-to-a-varargs-method-parameter
                *    Usage: Approved (Open Source) 

9. ViewMap.java:
    *    onCreate()
        *    Reference:
            *    http://stackoverflow.com/questions/32117468/android-studio-google-maps-how-to-redirect-camera-to-my-current-location-when-i
                *    Usage: Approved (Open Source) 
            *    http://stackoverflow.com/questions/18546234/mark-current-location-on-google-map
                *    Usage: Approved (Open Source) 
    *    onMapReady()
        *    Reference:
            *    http://stackoverflow.com/questions/7167604/how-accurately-should-i-store-latitude-and-longitude
                *    Usage: Approved (Open Source) 
                

10. (Borrowed the citation style from https://github.com/earthiverse/lonelyTwitter/wiki )

## 3rd Party Code

JEST is used to integrate our application with ElasticSearch.

***

### [JEST](https://github.com/searchbox-io/Jest/tree/es_1.0)
Copyright 2013 www.searchly.com

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this work except in compliance with the License. You may obtain a copy of the License in the LICENSE file, or at:

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.