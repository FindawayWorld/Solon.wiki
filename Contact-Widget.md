# Contact Widget

## COMPONENT
[src/components/ContactWidget](https://github.com/FindawayWorld/gateway/blob/contactPopup/src/components/ContactWidget.jsx)

Contact Widget uses [Formik](https://jaredpalmer.com/formik/). You can adjust the Contact Widget form to fit your needs. Currently, there are 5 inputs, 2 selects, and a textarea to get the values we wish to send to the corresponding form we are posting to in [MrContact](https://github.com/FindawayWorld/MrContact"). 

To sum up [MrContact](https://github.com/FindawayWorld/MrContact"), it receives a request, parses the query string, takes the query string value and then searches for the object with the matching value in either the [forms.dev.json](https://github.com/FindawayWorld/MrContact/blob/master/forms.dev.json) or [forms.prod.json](https://github.com/FindawayWorld/MrContact/blob/master/forms.prod.json) (depending on the NODE_ENV we use either the dev or the prod endpoint). Once the object is found then the data is sent to the email address within the found object.

[MrContact](https://github.com/FindawayWorld/MrContact") has 2 possible endpoints - DEV & PROD.

Pass the ID you wish to correspond with as ContactWidget's id prop. 
### Props example: 
````
<ContactWidget id="93617eea-1737-4846-a0eb-71bc3087bf80"/>
````

### API Example
**Request**

OnSubmit method is taking the values from the form and posting the data to the corresponding form with the matching id we attached to the base URL. 
````
axios({       
         method: 'POST',
         url: https://mrcontact-dev.findaway.com/93617eea-1737-4846-a0eb-71bc3087bf80,
         dataType: 'json',
         headers: { 'content-type': 'application/json' },
         data: JSON.stringify({
           subject: 'New message via Contact Widget',
           email: values.email,
           organization_name: values.orgName,
           your_name: values.name,
           phone: values.phone,
           organization_type: values.orgType,
           additional_notes: values.notes,
           location: `${values.city}, ${values.state},
    })
````
**Response**

Once MrContact sends back a 200 response a modal will pop up with a 'request successful' and Contact Widget will be hidden from view. 

To better understand mrContact checkout the [MrContact README](https://github.com/FindawayWorld/MrContact")

## SCSS
[src/scss/mods/_contact-widget.scss](https://github.com/FindawayWorld/gateway/blob/contactPopup/src/scss/mods/_contact-widget.scss)

Styles for the component ContactWidget and the Success Modal are in _contact-widget.scss.

## UTILS
[src/utils/fiftyStatesAbbrev.js](https://github.com/FindawayWorld/gateway/blob/contactPopup/src/utils/fiftyStatesAbbrev.js)

ContactWidget select state options are importing fiftyStates' array abbreviations as it's values. 