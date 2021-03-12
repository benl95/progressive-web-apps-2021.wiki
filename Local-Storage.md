# Local storage

localStorage is a property that allows JavaScript sites and apps to save key/value pairs in a web browser with no expiration date. This means the data stored in the browser will persist even after the browser window is closed.

## Cons

* Have to constantly keep back up of data to prevent loss
* The user is completely responsible for the safety of the data
* It is more difficult to share your data with others e.g. you need to upload on a hosted server and then either send an email or a link to the intended user
* Takes up more storage space if you store locally

## Testing

I didn't find a way to disable local storage manually. But apparently local storage can also be disabled if you disable your cookies. So I used this for testing

On Bol.com when I disable local storage the page is loaded ands requests to accept the cookies. If I click on the cookies the button doens't react and I'm basically stuck on this page.

<img width="1439" alt="Schermafbeelding 2021-03-12 om 12 04 41" src="https://user-images.githubusercontent.com/43675725/110932208-74b84d80-832b-11eb-8335-4a6f658eb355.png">

Logged out from my account and my preferred channels aren't shown.

<img width="1434" alt="Schermafbeelding 2021-03-12 om 12 05 58" src="https://user-images.githubusercontent.com/43675725/110932287-90235880-832b-11eb-9068-df03885830cd.png">

On Amazon.com I can't accept the cookies, but this is probably because cookies are also disabled. When I try to order something the button the continue button isn't responsive and I'm stuck on the page again.

<img width="1440" alt="Schermafbeelding 2021-03-12 om 12 05 30" src="https://user-images.githubusercontent.com/43675725/110932326-9fa2a180-832b-11eb-92fe-45f1c8516e3f.png">

## Sources

* [How to disable local storage](https://stackoverflow.com/questions/26550770/html5-can-session-storage-local-storage-be-disabled-and-cookies-enabled/31164410)
* [There is no simple solution for local storage](https://hacks.mozilla.org/2012/03/there-is-no-simple-solution-for-local-storage/)
* [Local storage - Javascript guide](https://blog.logrocket.com/localstorage-javascript-complete-guide/)