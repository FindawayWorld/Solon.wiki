# Contact Widget

### Component
[/src/components/ContactWidget](https://github.com/FindawayWorld/gateway/blob/contactPopup/src/components/ContactWidget.jsx)

Contact Widget is using [Formik](https://jaredpalmer.com/formik/). You can adjust the Contact Widget form to fit your needs. In the default component, there are 5 inputs, 2 selects, and a textarea to get the values necessary for the corresponding form we are posting to in [MrContact](https://github.com/FindawayWorld/MrContact"). 

[MrContact](https://github.com/FindawayWorld/MrContact") has 2 possible endpoints - DEV & PROD. The query string will be the ID of the form you want to find in MrContact after the POST request, and you will add it to the endpoint.
Pass the ID you wish to correspond with as ContactWidget's id prop. 
#### Component props example: 
````
<ContactWidget id="93617eea-1737-4846-a0eb-71bc3087bf80"/>
````

#### Api Example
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

MrContact gets the request and checks the [forms.dev.json](https://github.com/FindawayWorld/MrContact/blob/master/forms.dev.json) or [forms.prod.json](https://github.com/FindawayWorld/MrContact/blob/master/forms.prod.json) (depending on the NODE_ENV) for the object with the matching ID, once the object is found then the data is sent to the email value in that object.

Once MrContact sends back a 200 response a modal will pop up with a 'request successful' and Contact Widget will be hidden from view. 

To better understand mrContact checkout the [MrContact README](https://github.com/FindawayWorld/MrContact")

#### SCSS
[/src/scss/mods/_contact-widget.scss](https://github.com/FindawayWorld/gateway/blob/contactPopup/src/scss/mods/_contact-widget.scss)

Styles for the component ContactWidget and the Success Modal are in _contact-widget.scss.

#### Utils
[/src/utils/fiftyStatesAbbrev.js](https://github.com/FindawayWorld/gateway/blob/contactPopup/src/utils/fiftyStatesAbbrev.js)

ContactWidget select state options are importing fiftyStates' array abbreviations as it's values. 