Include both the gem in your Gemfile
    gem 'chosen-rails'
    gem 'country_state_select'

Include 'chosen-jquery' inside your application.js file
    //= require chosen-jquery

Include chosen inside stylesheet assets
    *= require chosen

Enable chosen javascript 

Create one coffee-script file eg scaffold.js.coffee
    $(document).on 'ready page:load', ->
      $('.chosen-select').change ->
        if $('#state_name option').size() > 1
          $("#state_name" ).chosen() //this will add the chosen-select in to the state select
        $("#state_name_chosen").empty();

      $('.chosen-select').chosen
        allow_single_deselect: true
        no_results_text: 'No results matched'
        width: '280px'

And this file must be included in application.js
    //= require chosen-jquery
    //= require scaffold
 above scaffold is required because we have put the js inside that if you put in other coffee file that that you have to include

And the country select option will be 
    <%= f.select :country_name, CountryStateSelect.countries.collect {|p| [ p[ 1], p[0] ] }, {}, id: 'country_id', :class=>'chosen-select' %>
And the state input box will be   
    <%= f.text_field :state_name ,:id=>'state_name', class: 'chosen-select' %>

Note: state class name will be the class name for select, so if you will put other class name it will not generate you chosen select for states