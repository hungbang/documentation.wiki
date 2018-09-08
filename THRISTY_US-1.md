- Here are the details of the changes that need to be made to the checkout page. Below is a screenshot of the current page where I have annotated the changes that are needed, either the removal of certain items (shown as Rimuovi questo) , fixing the cart button (Regolare questo) or the addition of new elements, which I have added using a wireframe tool. Underneath the screenshot is a description of each of the additions. The parts to be removed are highlighted in pink, and the new parts are highlighted in yellow.

- Add a listbox that shows all of the addresses for the customer who is logged in. We will have to change the address collection item in the database to include a “type” property, which will be one of the following values, RESIDENZA, AZIENDA, CONSEGNA (residence, business, delivery). The selected address when the page is first shown should be the RESIDENZA address. If there is no residency address then the selected address should be the AZIENDA, otherwise the selection should simply be the first address in the list. If either a RESIDENZA or AZIENDA address are present they should be indicated to the left of the address with the relevant icon from those attached to this email. The inclusion of the address type will mean a change to the backend, but for now concentrate on the frontend changes as I still need to think about the best way of making the database / backend changes.

- Add a new button to the right of the address list to add a new delivery address. When this is pressed a “popup” should be shown to allow the entry of a new address for delivery. This popup should follow the design styling of the other popups in use in the application, and should contain a single text entry box that uses the Google Places control to enter an address (see https://developers.google.com/maps/documentation/javascript/places-autocomplete ).

- Add a new section below the address selection box, titled “DATA E ORA DI CONSEGNA” (date and time of delivery).

- In this section add a radio group with the two options shown. The first, “Entro 30 minuti”,  means delivery within 30 minutes, and would result in the two combo controls being disabled. The second allows the user to choose a date and time for delivery, and enables the two combo controls.

- Add a combo style calendar for date selection, the default selection should be the current date.

- Add a combo for selecting the time of delivery, containing values for each 15 minute point during the full 24 hours of the day. The default value should be the 15 minute value higher than “current time + 45 minutes”, so if the current time is 09:57 the default value would be 10:45 (09:57 + 00:45 = 10:42, rounded UP to 10:45).

- Add a new label and text entry box below the credit card details, to allow the user to enter a coupon code.

- Replace the “ADD” link in the part detailing the costs (highlighted in yellow above, but with nothing in it) with a label showing the VALUE of the coupon being used. If no coupon has been used then the entire row, including the label “Coupon” should be hidden.
 

This should give you plenty to do for the time being, but as usual, if you have ANY questions, please ask me straight away before proceeding with any changes that you are unsure about.