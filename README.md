## What'sInMyPack
What'sInMyPack is an AI-Powered app for analyzing packaged food products using Google Gemini, providing nutritional information, identifying hidden harmful ingredients, generating a one line summary and assigning a Nutri-Score Rating.

## Technologies Used
* Python
* Flet
* Google Gemini API
* JSON
* FilePicker Services(Flet)
* dotenv
  
## How It Works
1) User selects the photo of the desired food item
2) The selected photo is passed onto Google Gemini
3) Google Gemini returns the nutritional information, ingredients, potentially harmful ingredients, one line summary and Nutri-score Rating in JSON format
4) The extracted information is displayed in the form of a scrollable table.

## Limitations
1) There is a delay of few seconds between clicking the Select Image of Food Item button and the display of the results
2) During this delay, the button is not rendered inactive.
   
## Disclaimer
What'sInMyPack uses AI-generated content  based on publicly available information.

Some information may be outdated, incomplete, or inaccurate. Users are advised to independently verify the information provided by the application before making dietary or health-related decisions.

## Credits
* Microsoft Copilot - Helped me learn Flet from scratch and assisted in debugging individual modules throughout development.
* My Father - Introduced me to AI integration in Python and inspired me to explore practical AI-powered applications.
* Kharanshu Mehta - Designed the App Icon.
