# Welcome to the DogApp wiki!
I think I should start a wiki. so here it is

I can't think of what to say. this app does not have much things that need explaining

this is the code for getting the img and posting it to the server. please improve it

it uses the p5.js lib. `img1` is where the image get stored. it gets displayed in another function, and also posted to the server
```javascript
let num = 1;

async function getDogImg(){
    const responce = await fetch('https://random.dog/woof.json')
    const json = await responce.json()
    if(checkURL(json.url)){
        img1 = loadImage(json.url);
        ok = true;
        console.log(json.url);
        const url = {
            url : json.url,
            number : num
        }
        await postData('http://localhost:3000/dog', url)
        num++;
    } else {
        ok = false
    }
}
async function postData(url = '', data = {}) {
    const response = await fetch(url, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(data)
    });
    return response.json();
}
```
ok, now that that's over

I am aware that this is the worst wiki ever