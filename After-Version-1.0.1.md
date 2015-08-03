Create select box just follow below steps:

First put this to the application.js file to load the js file

    //= require country_state_select

It will create for you a select option, just care about 'id' if you want to update your state field 

    <%= f.select :country_name, CountryStateSelect.countries.collect {|p| [ p[ 1], p[0] ] }, {}, id: 'country_id' %>

Create your state like mention below, and take care about id of the select field if you will change this then it will now work as it should be 
    <%= f.text_field :state_name ,:id=> 'state_name'%>
 