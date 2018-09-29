## Index

<a href="#compatibility">**Anki Version Compatibility**</a>
* <a href="#anki 1 compatibility">Is this plugin compatible with Anki 1?</a>
* <a href="#anki 2 compatibility">Is this plugin compatible with Anki 2.0?</a>

<a href="#Notes and models">**Notes and models**</a>
* <a href="#basic advanced">Korean (basic)", "Korean (advanced)": Which one should I use?</a>
* <a href="#basic advanced differences">What's the difference between "Korean (basic)" and "Korean (advanced)"?</a>
* <a href="#cloze">Is it possible to use Korean with cloze cards?</a>
* <a href="#listening">Can I have cards for listening comprehension?</a>
* <a href="#silhouette">What is the Silhouette field for?</a>

<a href="#Issues">**Issues**</a>
* <a href="#unanswered question">I didn't find an answer to my question</a>

<a name="compatibility">

## Anki Version Compatibility 

<a name="anki 1 compatibility">

### Is this plugin compatible with Anki 1? 

I have not tested this, but it's unlikely. 

<a name="anki 2 compatibility">

### Is this plugin compatible with Anki 2.0? 

I have not tested this, but it's likely.

<a name="Notes and models">

## Notes and models 

<a name="basic advanced">

### "Korean (basic)", "Korean (advanced)": Which one should I use? 

You can start with Basic until you're familiar with Anki customization.
You can transform a Basic type into an Advanced one, and back: just follow the [Anki manual](http://ankisrs.net/docs/manual.html#customizing-fields).

<a name="basic advanced differences">

### What's the difference between "Korean (basic)" and "Korean (advanced)"? 

"Korean (basic)" only has recognition (Korean->English) cards; while "Korean (advanced)" has both recall and recognition (Hanzi->meaning) cards.

"Korean (advanced)" also has some extra fields. If you start from a "Korean (basic)" note type and add the fields by hand, they will be recognized automatically.
* Silhouette: will convert “안녕, 친구” into “_ _ ,  _ _”, to be displayed on the front side of recall cards.
* Comment: a place to add additional information, such as synonyms and mnemonics.

<a name="cloze">

### Is it possible to use Korean with cloze cards?

Yes, it's possible.
First, duplicate the Cloze type. Then, rename the 1st field to "Korean", and add "English", "Hanja" and "Sound" fields. Don't forget to adjust your front/back templates to your liking.

<a name="listening">

### Can I have cards for listening comprehension? 

You can add one yourself easily (this is one of Anki's more powerful features). 
Here's to make a "Listening" model:

1. Click on Add
2. Select your "Korean (Advanced)" note type, and click on "Cards"
3. Click on "+" in the upper right corner
4. Replace the contents of the "Front Template" with "{{Sound}}Listen!"
5. Click "More->Rename", and rename "Card3" to "Listening"

<a name="silhouette">

### What is the Silhouette field for? 

Silhouette is meant to be added to the front side of recall cards. It will hint you at what word you're trying to remember. 

Eg: "My head is spinning" can be written "头昏" or "头昏眼花". If you know both, Silhouette will help you remember what you're looking for.

Silhouette also leaves out non-Korean characters. This will help you create notes for grammar forms. Eg, "The more A, the more B" can be written "越A越B“. Silhouetting will give "_A_B", which expresses clearly what you're trying to remember without revealing it.

<a name="issues">

## Issues 

<a name="unanswered question">

### I didn't find an answer to my question 

Please ask it:
* on the [support thread](https://anki.tenderapp.com/discussions/add-ons/) for general usage questions
* on the [developers thread](https://anki.tenderapp.com/discussions/add-ons/) for discussing the future of the add-on