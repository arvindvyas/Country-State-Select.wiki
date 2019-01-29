If you have some sort of authentification method applied to your controllers, and you have done well all the steps in order to implement this gem, you will get a 401 error unauthorized

```
Started POST "/find_cities" for 127.0.0.1
Processing by CountryStateSelect::CscsController#find_cities as JSON
  Parameters: {"country_id"=>"", "state_id"=>""}
Completed 401 Unauthorized in 1ms (ActiveRecord: 0.0ms)
```

This is because whenever you click on a country or state, the gem will make an AJAX request to the rails server, so the javascript willget the information of the states or cities that belongs to the country or state you picked up.

If you have set the *before_action* on your application controller in order to make an authentication on your methods, this before action will still be applied to the controller provided by CountryStateSelect gem.

The workaround I found to solve this issue is to create a controller with the same name and location of the controller in the gem, and there you can customize it so you can bypass any authenthification method you've got.

### Step 1

Create the directory

`mkdir app/controllers/country_state_select`

### Step 2

Create the controller file

`touch app/controllers/country_state_select/cscs_controller.rb`

### Step 3

Edit the brand new file, and put the contents of the original file located on this gem:

```
#@author : Arvind Vyas
module CountryStateSelect
  class CscsController < ApplicationController
    def find_states
      csc =   CS.states(params[:country_id])

       respond_to do |format|
         format.json { render :json => csc.to_a}
      end
    end

    # Sent it to state_id and  country id it will return cities of that states
    def find_cities
      cities = CS.cities(params[:state_id].to_sym, params[:country_id].to_sym)

      respond_to do |format|
         format.json { render :json => cities.to_a}
      end
    end
  end
end
```

### Step 4

Add your custom code to the file, I've put a skip_before_action so I can skip de authentication method on this controller

```
#@author : Arvind Vyas
module CountryStateSelect
  class CscsController < ApplicationController
    skip_before_action :authenticate_user
    def find_states
      csc =   CS.states(params[:country_id])
    ....
```