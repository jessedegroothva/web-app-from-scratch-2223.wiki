![image](https://user-images.githubusercontent.com/90199203/218711235-ea08e3fb-5d08-40f4-a003-ae5b00c48ffa.png)

![image](https://user-images.githubusercontent.com/90199203/218711627-61eb7475-d6ed-460c-b576-e381b91b095b.png)

![image](https://user-images.githubusercontent.com/90199203/218711707-075a58e3-e9c2-46cc-a22a-762bac51eb69.png)

De afbeelding hierboven is een lo-fi prototype van de pagina’s die ik wil maken

In de dag 2 van WAFS werdt er uitgelegd over states. Die was ik vergeten toe te voegen in mijn ontwerp. Daarom heb ik nagedacht over de states die ik op elke pagina wil toevoegen.

**Home:**
- Loading state
- Partial state
- Blank state

**Restultaat:**
- Loading state
- Partial state
- Blank state

**Detail:**
- Loading state
- Partial state
- Blank state

![image](https://user-images.githubusercontent.com/90199203/218712141-390beea0-db95-492f-af68-e3d2c57f4637.png)
![image](https://user-images.githubusercontent.com/90199203/218712201-30b43608-09af-4c8f-8fbd-3627097383b5.png)

Om de data op te halen uit de API heb ik naar mijn code van vorige week gekeken. Daar zag ik deze code staan. Ik wist ongeveer wel wat er gebeurde maar niet speciefiek wat de code deed en hoe ik het zelf moest invullen

`const nameP = document.querySelector('#name');
const slugP = document.querySelector('#slug');
const cohortP = document.querySelector('#cohort');
const websiteP = document.querySelector('#website');

function fetchData (){
    const url = 'https://whois.fdnd.nl/api/v1/member?id=cldepeeey3wva0bw5mlg9m85m'
  
    const data = fetch(url)
                      .then(response => response.json())
                      .then(data => {
                            changeHTML(data)
                      })

    }

function changeHTML (data) {
      const nameData = data.member.name
      nameP.insertAdjacentHTML('beforeend', `${nameData}`) 

      const slugData = data.member.slug
      slugP.insertAdjacentHTML('beforeend', `${slugData}`) 

      const cohortData = data.member.cohort
      cohortP.insertAdjacentHTML('beforeend', `${cohortData}`) 

      const websiteData = data.member.website
      websiteP.insertAdjacentHTML('beforeend', `${websiteData}`) 
}

fetchData();`

Deze code heb ik gecopieerd en geprobeerd om alleen de namen te veranderen. Dat zag er zo uit:
`// const webImage = document.querySelector('#schilderij');
// const schilderP = document.querySelector('#schilder');
const titleP = document.querySelector('#title');

function fetchData (){
    const url = 'https://www.rijksmuseum.nl/api/nl/collection?key=9ZKSEiYs&involvedMaker=Rembrandt+van+Rijn'
  
    const data = fetch(url)
                      .then(response => response.json())
                      .then(data => {
                            changeHTML(data)
                      })

    }

    function changeHTML (data) {
        console.log(data);
        if (data) {
          const titleData = data.member.title
          titleP.insertAdjacentHTML('beforeend', `${titleData}`) 
      
        //   const webImageData = data.member.webImage.url
        //   webImage.insertAdjacentHTML('beforeend', `<img src="${webImageData}" alt="">`) 
        }
    }

    fetchData();`

Uiteindelijk had ik door dat de namen die ik gaf in de fuction incorrect waren bij het ophalen van de API data. Daar kwam ik achter door GTP chat te gebruiken om feedback te vragen op mijn werk. Het opladen van de img heb ik wel moeite mee.

`const title = document.querySelector('#title');
const schilder = document.querySelector('#schilder')
const img = document.querySelector('#schilderij')

function fetchData (){
    const url = 'https://www.rijksmuseum.nl/api/nl/collection?key=9ZKSEiYs&involvedMaker=Rembrandt+van+Rijn'
  
    const data = fetch(url)
                      .then(response => response.json())
                      .then(data => {
                            changeHTML(data)
                      })

    }

    function changeHTML (data) {
        console.log(data);
        if (data) {
          const titleData = data.artObjects[0].title;
          title.insertAdjacentHTML('beforeend', `${titleData}`);

          const schilderData = data.artObjects[0].principalOrFirstMaker;
          schilder.insertAdjacentHTML('beforeend', `${schilderData}`);

          const schilderijData = data.artObjects[0].webImage.url;
          schilderij.insertAdjacentHTML('beforeend', `${schilderijData}`);
        }
    }
    
fetchData();
`

![image](https://user-images.githubusercontent.com/90199203/218712592-73e0bd14-9949-4a99-9392-4279df34bd2f.png)
(Notitie die ik heb gemaakt)

![image](https://user-images.githubusercontent.com/90199203/218712699-80b400a0-9008-4c09-96cb-bf9d1821ee13.png)

In de afbeelding hierboven heb ik de font ‘Inter’ toegevoegd en heb ik meer geled op de leesbaarheid.

vervolgens heb ik geprobeerd de ‘for loop’ toe te voegen, maar dat pakte niet helemaal uit zoals ik wilde.

![image](https://user-images.githubusercontent.com/90199203/218713037-14601ae5-3f4b-4252-9924-0b54b9e3d988.png)
Ik zag dat de data werdt geladen in de ‘ul’ en niet in de ‘li’. Dit zorgde ervoor dat alle info werdt geladen onder elkaar. Ook had ik alleen de ‘ul’ gestijled en niet de ‘li’. Toen ik dat had aangepast zag het er al veel beter uit.

![image](https://user-images.githubusercontent.com/90199203/218713266-4b1b3161-db81-4db4-afd5-a62c112ab8b2.png)
![image](https://user-images.githubusercontent.com/90199203/218713332-f651bcba-9adc-4a0d-a94e-7d239e97cfbb.png)
Om afbeeldingen sneller te laden heb ik deze code toegevoegd: ‘replace('=s0', '=s400');’ achter de variable waar ik de img aanvraag van de API.

`main ul li img{
    width: 100%;
    height: 30%;
    object-fit: cover;
    padding-bottom: 1rem;
}`

Met deze code heb ik voor elkaar gekregen om de afbeeldingen goed te laden (zonder cofetti images)

Dit zijn een aantal bronnen waar ik mijn code heb geleerd/ inspiratie heb gekregen en toegepast:


**for loop:**
[How to Populate HTML with JavaScript](https://www.tutorialrepublic.com/faq/how-to-populate-html-with-javascript.php)
[Manipulating HTML with JavaScript](https://www.digitalocean.com/community/tutorials/how-to-manipulate-the-dom-beginners)

**Click event listener:**
[JavaScript for Loop](https://www.w3schools.com/js/js_loop_for.asp)
[A Beginner’s Guide to JavaScript’s “for” Loops](https://www.freecodecamp.org/news/a-beginners-guide-to-javascripts-for-loops/)

**HTML-elementen aanmaken in JavaScript:**
[JavaScript Click Event](https://www.w3schools.com/jsref/event_onclick.asp)
[How to Add a Click Event in JavaScript](https://www.digitalocean.com/community/tutorials/how-to-add-click-event-listeners-in-javascript)


**Creating and Modifying HTML Elements with JavaScript:** (https://www.digitalocean.com/community/tutorials/how-to-create-and-modify-html-elements-with-javascript)
[Creating HTML Elements with JavaScript](https://htmldog.com/guides/javascript/advanced/creatingelements/)

**Het toevoegen van event listeners:**
[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)
[W3Schools](https://www.w3schools.com/js/js_htmldom_eventlistener.asp)

**fetch() API:**
[MDN web docs](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
[W3Schools](https://www.w3schools.com/js/js_api_fetch.asp)