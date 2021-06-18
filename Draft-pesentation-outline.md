## Slide 1 : Intro

Show image of our Zulu translation of a sample drug’s info. And ask “raise your hand if you don’t know what is going on here”
Then show the same info in English. Explain that although this might make much more sense to us, to many people this is in fact the more intimidating text.

##  Slide 2: Problem statement

Show some stats visually:
* Only 11% of South Africans are native English speakers. 
* The explanatory papers in medicine boxes only come in X of the 11 national languages 
* If people who are not proficient in these X languages are not aware of the side effects or counterindications of their medication, this could have dangerous consequences for their health

## Slide 3: The solution

RainbowMeds aims to overcome that language barrier by offering a digital tool that allows people to access information about their medication in more South African languages.

## Slide 4: How it works

Show image of landing page, explain that the user talks directly to the WA bot. The bot asks the language, then asks the drug, then asks what info about the drug. It then fetched that info from the FDA website, runs it through Google translation, and presents the user with the answer in their chosen language. All in real time.

## Slide 5: Rollout plan

Show table of version 1, version 2, and version X:
* V1 (MVP) has English and Zulu, has WA only, has the 10 most common medicines in SA, and can give info about 3 drug properties (dosage, side effects and counter indications). Landing page in English.
* V2 (when Botlhale allows for csv upload of example phrases) has Afrikaans, Sesotho and isiXhosa (because Google API supports those), has WA only, has all medicines in the fda database, and can give info about all drug properties. Landing page in supported languages.
* VX would be someday in the future where translation APIs are available for the remaining SA languages. And would include a mapping of SA drug brand names to their pharmaceutical names that can be looked up in the fda. And could possibly include USSD? Could include integrations with major pharmacy/dispensaries in SA for more services.

## Slide 5: Business case

Why WA? Because it means a very low overhead to run it (no big app to build and maintain). Also, people in SA May be more familiar with WA than with other apps or web-based chatbots. 

Initially we recommend it be offered for free, because why charge certain population groups for information that is available for free for other population groups? 

But if it gets traction and hits a certain number of users, partnerships with big players such as government, Dischem or Discovery could be explored. This could include them expanding the bot to provide details about their products, or government using the database for public awareness campaigns. At that point the service could be expanded and possibly  monetised.

## Slide 6: team and credits

Show a slide of the 4 of us with a 1 sentence bio. Also credit Botlhale, Dado etc for the u deleting software and the support during the MVP process

## Slide 7/Annex:

Could show a graph of the solution's architecture and stack?