Here you will find the proces and steps i took to get to the end result.

# Table of contents

- [Week 1](#week-1---1-feb-2021)
   * [Result week 1](#result-week-1)
   * [Feedback from peers](#feedback-from-peers)
- [Week 2](#week-2---8-feb-2021)
   * [To Do this week](#to-do)
   * [Result week 2](#result-week-2)
   * [Feedback from peers](#feedback-from-peers-1)
- [Week 3](#week-3---15-feb-2021)
   * [To Do this week](#to-do-1)
   * [Feedback from peers](#feedback-from-peers-2)
# Week 1 - 1 feb 2021
In the first week i retrieved data from the API LastFM with XMLhttpRequest. As example i used the artist ACDC to get data.

`var url = 'http://ws.audioscrobbler.com/2.0/?method=artist.gettopalbums&artist=acdc&api_key='apikey'&format=json';`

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

### to do:
- [X] Change ES5 var
- [X] Split the API url
- [X] try to use fetch instead of XMLhttpRequest
- [X] split the code, forEach function outside if/else statement
- [X] Modules
- [X] Actor and Interaction Diagram

I started by first processing the feedback step by step. I changed the ES5 `var` to `const`. After that i split up the URL from the API:

    const endpoint = 'https://ws.audioscrobbler.com/2.0/?method=';
    const method = 'artist.gettopalbums'; 
    const apiKey = 'apiKey-Code';
    const url = `${endpoint}${method}&artist=${artistName}&api_key=${apiKey}&format=json`; 

After that I used fetch to get the data, with promises: 

    return fetch(url)
        .then(response => response.json())
        .then(data => {            
            console.log(data);
            showResults(data);
        })
        // if url or api doesn't work it sends
        .catch((err) => console.log('error')); 
    };

I added an extra feature so the user can now search every artist within the API in an input field. I added an eventListener 'submit' on the input field and sent the input value, the artist the user searches for, to the function to get the data from de JSON file. So the API URL automatically has the artist name the user wants to search for in the url. For example if the user wants albums from Queen: const url = `${endpoint}${method}&artist=${artistName}&api_key=${apiKey}&format=json` The _artistName_ would then be Queen within the url.

For extra feedback to the user i also added: 

    const searchResult = document.createElement('p');
    searchResult.textContent = `Showing results for '${artistName}'`; 
    section.appendChild(searchResult);

This will show above the albums as example it can show 'Showing results for 'Queen''. So the user knows what he/she searched for.

After i processed all the feedback my next step was to make a Actor and Interaction diagram so that its clear what the flow is in my code and which actors i need in my code:

![](https://user-images.githubusercontent.com/60745348/107972823-aea86500-6fb4-11eb-8994-37f3faae8b62.png) 
![](https://user-images.githubusercontent.com/60745348/107972826-b0722880-6fb4-11eb-8000-e2e80a772126.png) 

When my diagrams were finished i started to split up my code into modules. With the following actors: 
- main.js
- api.js (get API data)
- render.js (data rendering in HTML)
- search.js (the eventListener)

To link the script with modules i used the following line and added it in my body in my index.html:

   `<script src="js/main.js" type="module"></script>`

I had some issues with my localhost and it took some time in the terminal and changing directories until it worked, the problem was probably Icloud and rights. But after that it worked and i could use my localhost with the modules, because modules don't work within the file system on my own computer.

## Result week 2:
![](https://user-images.githubusercontent.com/60745348/107972153-b61b3e80-6fb3-11eb-9ce9-f24db1268124.png)

### Feedback from peers:
**Repo:**
- Show more content + code of your process per week
- Put process in Wiki, not ReadMe
- Put a description of my API and Web App in Readme plus an installation guide.

**Web App:**
- Overview page is a bit empty no content only input field small, as a tip maybe show popular music here
- Some albums didn't have a cover photo or where completely empty
- A tip was to give more feedback to user, it wasn't clear what you have to search for in the input

**Code:**
- Consistent coding, i put comments besides AND above code, someone said as a tip that it was cleaner to put comments above code.
- I linked my script in the body but because modules are deferred by default its better to put it in the head in my index.html.
- Provide a solid HTML document (article and section didn't have an heading)
- Filter empty or broken albums in overview page
- Refactor waterfall code to returning values (could have)
- Implement a router and routes to detail page

**Diagram:**
- Actor diagram: put arrows between actors to show dependencies.

# Week 3 - 15 feb 2021

### To do:
- [ ] filter albums that are empty (manipulate data, with filter or sort)
- [ ] Detail page router
- [X] change overview page
- [X] more feedback to user (in search input more hints plus on overview page)
- [ ] Refactor code (waterfall code)
- [X] Actor diagram show dependencies
- [X] change Readme (write proces in Wiki)

I changed the actor diagram and now it has arrows to show the dependencies. 

![](https://user-images.githubusercontent.com/60745348/107937991-fd3e0b00-6f84-11eb-97ce-6e926c6ed8ff.png)

After that I added the routie.js from Greg Allen, [http://projects.jga.me/routie](http://projects.jga.me/routie). To implement routes to a detailpage when a user clicks on an album. I linked the script at the bottom of the body in index.html.
Next I added a link around the paragraph and image that gets rendered after the data is fetched. That link has the name #album/album.name when the user clicks on it. 

I added the following to the module document render.js:

    const link = document.createElement('a');
    link.href = '#album/${loading.name}'; 
    link.appendChild(img);
    link.appendChild(p);

After that i made a function in the main.js:

    function router() {
        routie('album/:albumName', function(albumName){
        console.log(albumName);
        });
    };

So when the user clicks on an album and the window browser has an #album/albumName, that function gets called.
I also changed the first 'page' in the browser the user sees when it first enters the app:

![](https://user-images.githubusercontent.com/60745348/108399981-0516dd00-721b-11eb-9880-47a3bc230d24.png)

There is some more feedback so the user knows what to do within the app. 
So this week, i changed my ReadMe, made pages in my Wiki for the process to the end result. I added the routie.js, js routing library en tested it within my code if it worked. I added some more features and content to give the user more feedback. Plus i changed the diagrams.

### Feedback from peers:
- Change actor diagram
- Make a detailpage
- add filter to filter albums without any content
- An error or loading state toward user for feedback

### To do before deadline:
- [X] filter albums that are empty (manipulate data, with filter or sort)
- [X] Detail page router
- [X] Change diagrams
- [X] Error and/or loading state for feedback
- [X] clean code, refactor code more structure.
- [X] add info javascript fundamentals to ReadMe plus installation guide
