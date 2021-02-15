Here you will find the proces and steps i took to get to the end result.

# Week 1 - 1 feb 2021
In the first week i retrieved data from the API LastFM with XMLhttpRequest. As example i used the artist ACDC to get data.

`var url = 'http://ws.audioscrobbler.com/2.0/?method=artist.gettopalbums&artist=acdc&api_key=9445b881096d29d7c6de9f9d2eb6b50d&format=json';`

`var request = new XMLHttpRequest();` 

`request.open('GET', url, true);`

`request.send();`

When i retrieved the data my next step was to render the data into HTML, i first tried to get the data from the first album and render it in HTML: 

`request.onload = function() {`

    var data = JSON.parse(this.response);
    p.textContent = data.topalbums.album[0].name;
    img.src = data.topalbums.album[0].image[3]['#text'];
    body.appendChild(article);
    article.appendChild(img);
    article.appendChild(p);
`}`

It took some tries because it was nested, data.topalbums.album. And after some research i also knew how to get the image source from the api with `data.topalbums.album[0].image[3]['#text']` with ['#text']. When that worked i tried to load every album with foreach, using if/else statement (if api data couldn't be loaded you got an error):

`
if(request.status >= 200 && request.status < 400){`

        data.topalbums.album.forEach((loading) => {
            var article = document.createElement('article');
            var p = document.createElement('p');
            var img = document.createElement('img');

            p.textContent = loading.name;
            img.src = loading.image[3]['#text'];

            body.appendChild(article);
            article.appendChild(img);
            article.appendChild(p);
        });
    } else{
        console.log('error');
    };`

## Result week 1:
![](https://user-images.githubusercontent.com/60745348/107945935-9c1c3480-6f90-11eb-8a1e-10b088f5e6cf.png)

### Feedback from peers:
**Repo:**
- Put a description about the application
- Files in .gitignore
- State which API you use in your application

**Code:**
- Tip to use fetch to get data instead of XMLrequest
- I used ES5 and ES6 functions plus ES5 var instead of const or let, code wasn't consistent. 
- split API url into variables like this:

`const method = 'artist.gettopalbums'`

`const artist = 'acdc'`

`const apiKey= '9445b881096d29d7c6de9f9d2eb6b50d'`

`const url = https://ws.audioscrobbler.com/2.0/?method=${method}&artist=${artist}&api_key=${apiKey}&format=json`

- As a tip to not put everything in the if\else statement, because i render it in the if/else in a forEach

# Week 2 - 8 feb 2021

# Week 3 - 15 feb 2021
