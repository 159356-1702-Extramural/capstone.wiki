## Data api V1.1 ##

https://drive.google.com/open?id=0B1fKre4H6ytGcEFkbGVJSTVrakU


### Client to Server ###
There are 2 parts to the data api that transfers from client to server.  The action object is listed in the Server to Client list below.

        function data_package(){  
            this.turn_type  = '';    --> used after arriving at socket redirect package
            this.player     = -1;  --> Player object. (different for each player)
            this.actions    = [];    --> all data used to create the next round
	}

### The Data_package object ###

	created with: new Data_package();

- data_type
  - string i.e.
    - 'setup_phase
    - 'turn_data'
    - _(add more here)_

- player_id
  - int i.e. 0

- Actions
  - array ie [action, action, action...]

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

- turn_type options:
  - 'setup'            _> used for settlement placement phase_
  - 'update_board'     _> used to quickly update current game state_
  - 'turn_complete'    _> send turn data to the server_
  - 'turn_resolution'  _>receive previous turn data from server and new turn data_ 
  -  ....

- Player               _> A player object_

- Game_state           _> Game state object to hold all game data_

### The Player Object ###

	created with: new Player();

- id
  - int      i.e. 0

- name
  - string   i.e. 'Craig'

- color
  - string   i.e. '#123456'

- score                 _> all score values for current player
  - array    i.e. [{'total_points': 0, 'victory_points': 0, 'longest_road': false, 'largest_army': false}]

- Action                _> A player object_

- Cards                 _> A player object_

### The Game_state Object ###

- players_data          _> data about all players to populate ui
  - array  i.e. [{id:0,name:'Craig', points:4, color:'#123456'} , {id:1,name:'Barry', points:2, color:'#654321'} ...]

- round_number
  - int    i.e. 0

- board_setup
  
- road_nodes

- city_nodes

- settlement_nodes

- dice_values
  - array  i.e. [1,5]

### The Action Object ###

	created with: new Action();

- action_type:
  - string i.e.
    - 'build_settlement'
    - 'build_road'
    - 'build_city'
    - 'year_of_plenty'
    - 'monopoly'
    - 'soldier_knight'
    - 'road_building'
    - ... __(add more here)__

- action_result:  _> to tell client whether action in previous turn was successful_
  - bool    i.e.  true

- action_data will vary depending on action_type

- boost_cards  _> cards used to boost an action_
  - array     i.e. ['sheep','sheep','lumber']  _> allows boost_cards.length to determine winner

### The Cards Object ###

	created with: new Cards();

- resource_cards  _> these are all the cards in the Player object on the server side for use in the current turn
  - array i.e. [{'sheep':2, 'lumber':0...}];

- dev_cards
  - array i.e. [{'knight': 0, 'year_of_plenty':0,... }]

- victory_pt_cards
  - array i.e. [{'longest_road':true, 'biggest_army: false, }]

- round_distribution  _> purely to show player which cards they receive this turn_
  - array i.e. [{'sheep':2, 'lumber':0...}];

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