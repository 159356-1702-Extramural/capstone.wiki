## Data api ##

There are 3 parts to the data api allowing data to be transmitted without lots of added empty objects
They are in app/communal/{files.js} 

	function Data_package(){  
            this.turn_type  = '';  
            this.board_data = null;  
            this.actions    = [];
            this.player_id  = -1;
	}
  
	function Action(){  
            this.action_type    = '';  
            this.action_result  = false;
            this.action_data    = [];  
            this.action_message = '';  
            this.cards          = [];  
            this.boost_cards    = [];  
	}
  
	function Cards(){  
            this.brick  = 0;  
            this.wheat  = 0;  
            this.sheep  = 0;  
            this.wood   = 0;  
            this.ore    = 0;  
        }

### The Data_package object ###

	created with: new Data_package();

- has turn_type options of:
  - 'setup' _> used for settlement placement phase_
  - 'update_board' _> used to quickly update current game state_
  - 'turn_complete' _> send turn data to the server_
  - 'turn_resolution' _>receive previous turn data from server and new turn data_ 

- board_data _> all board data used to render game_
- actions array _> array of action objects_
- player_id _> int holding current players id_

### The Action Object ###

	created with: new Action();

- has an action_type of:
  - 'build_settlement'
  - 'build_road'
  - 'build_city'
  - 'year_of_plenty'
  - 'monopoly'
  - 'soldier_knight'
  - 'road_building'
  - 'new turn' _>receive cards_ ???is this sent with board data???
  - ...

- has an action_result:
  - to tell client whether action in previous turn was successful

- action_data will vary depending on action_type

- cards
  - are the cards used to buy this current action

- boost_cards
  - are used to ensure success

### The Cards Object ###

	created with: new Cards();

- keep identity of cards seperate for each action for checks and balances and to pass cards back cards on failure