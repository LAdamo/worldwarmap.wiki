Wiki Entry #7: End of weekend report. 

Overall, this Sunday's work was a success.Two things were accomplished: The creation of a major event drop down menu (top left corner), and changing Wikipedia articles in accordance with the sliders position. 

**1) Major Event Dropdown Menu**

I decided to replace the casualty counter with a major events (due to reasons outlined in the previous post). The creation of this was pretty simple coding-wise: 

if(output.innerHTML === x)
(other code) 
document.getElementById("dropdownChart").src = "drop16.png"
document.getElementById("dDown").src = "drop16.png" 
document.getElementById("dropdownDesc").innerHTML = "The Battle of Britain begins with Luftwaffe raids on channel shipping."

So, as the position of the slider changes, the image source (for big and small) as well as text desc of event changes. The most time consuming element of this was mulling through my WW2 notes and selecting appropriate events, and cropping images. I'm very happy with how this turned out. It probably took me 3 hours, leaving the rest of the afternoon (and night) to sort through the next issue. 

**2) Changing Wikipedia source **

Along side registering the slider position, this was the most difficult coding part of the project. I ran into a ton of bumps along the way. I'll briefly overview: 

I originally tried to use the same strategy as previous slider-switching elements: Changing the source link using document.getElementById. But, as shown by this video, this did not work; the source of the wiki page switches in the code, but it does not display in the page: https://m.youtube.com/watch?v=y7GD5cofIK4


So, I decided that this approach would not work. So, I decided that instead that I would replace the whole embedding, as opposed to just the link inside it. Here is an example of what that looks like in code: 

const wikibox = document.getElementById("wikibox")
const clone = wikibox.cloneNode(true)
clone.setAttribute("src", "https://en.wikipedia.org/wiki/Tripartite_Pact")
wikibox.parentNode.replaceChild(clone, wikibox)

So, in short, this clones the embeddment (id = wikibox), and replaces it with a new link. Working with these new JS variables, such as const and parent - child was very difficult to originally understand, but I got a grasp of what they do after some research on SO and W3schools. 

So, overall, I am very proud of how Sunday went. This was the last day before the project was due, so the result produced by the end of the night was to be my final product.




