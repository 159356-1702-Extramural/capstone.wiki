## Data api V1.1##

https://drive.google.com/open?id=0B1fKre4H6ytGcEFkbGVJSTVrakU


### Server to Client ###
There are 5 parts to the data api allowing data to be transmitted without lots of added empty objects
Four are in app/data_api/{files.js} and one is in public/data_api/{file.js} so that it can be used in both directions 

	function data_package(){  
            this.turn_type  = '';    --> used after arriving at socket redirect package
            this.Player     = null;  --> Player object. (different for each player)
            this.Game_state = [];    --> all data used to create the next round
	}

        function Player(){
            this.id             = -1;  
            this.name           = '';
            this.color          = '';  
            this.Actions        = [];  
            this.score          = [];  
            this.Cards          = new Cards(); 
        }

	function Action(){  
            this.action_type    = '';  
            this.action_result  = false;
            this.action_data    = [];   
            this.boost_cards    = [];  
	}
  
	function Cards(){  
            this.resource_cards     = {'sheep':0, ...}; // total cards player has for this round
            this.dev_cards          = {'knight': 0, 'year_of_plenty': 0 ...};   
            this.victory_pt_cards   = {'library':false, 'longest_road':false...};  
            this.round_distribution = {'sheep':0, ...};  // carries resources distributed for the round (used for display purposes only)  
        }

	function Game_state(){  
            this.players_data   = {id:0, name:'string', points: 7, color: '#123456'},{;  
            this.round_number   = 1;
            this.board_setup    = []; //carries all board information  
            this.road_nodes     = [];
            this.build_nodes    = [];
            this.dice_values    = [2,5];
	}

### The Data_package object ###

	created with: new Data_package();

- has turn_type options of:
  - 'setup' _> used for settlement placement phase_
  - 'update_board' _> used to quickly update current game state_
  - 'turn_complete' _> send turn data to the server_
  - 'turn_resolution' _>receive previous turn data from server and new turn data_ 

- Player _> A player object_
- Game_state _> Game state object to hold all game data_

#### rewrite finished here for the night above is acurate #####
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

### Example ###

    /**
     * Data Package examples
     */
    
    var Data_package = require('../app/shared/data_package.js');
    var Action = require('../app/shared/action.js');
    var Cards = require('../app/shared/cards.js');
    
    // Sending turn data to start a game

    var data = new Data_package();
    var action = new Action();
    var cards = new Cards();

    //add cards from dice roll
    cards.addCard("sheep");
    cards.addCard("wood");

    //action here is resouce distribution
    action.action_type = "resources";
    action.cards = cards;

    //packaged as resources and game board state
    data.turn_type = 'new_turn_data';
    data.board_data = []; // <-- Add board data here
    data.add_actions(action);