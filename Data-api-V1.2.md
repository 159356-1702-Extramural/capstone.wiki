## Data api V1.1 ##

https://drive.google.com/open?id=0B1fKre4H6ytGcEFkbGVJSTVrakU


### Client to Server ###
There are 2 parts to the data api that transfers from client to server.  The action and card objects are listed in the Server to Client list below but are also available in the Client to Server exchange

        function data_package(){  
            this.turn_type  = '';    --> used after arriving at socket redirect package
            this.player     = -1;  --> Player object. (different for each player)
            this.actions    = [];    --> all data used to create the next round
	}
	function Action(){  
            this.action_type    = '';  
            this.action_result  = 2;
            this.action_data    = [];   
            this.boost_cards    = [];  
	}
  
	function Cards(){  
            this.resource_cards     = {'sheep':0, ...}; // total cards player has for this round
            this.dev_cards          = {'knight': 0, 'year_of_plenty': 0 ...};   
            this.victory_pt_cards   = {'library':false, 'longest_road':false...};  
        }

### The Data_package object ###

	created with: new Data_package();

- data_type
  - string
    - 'setup_phase
    - 'turn_data'
    - _(add more here)_

- player_id
  - int -> 0

- Actions
  - array -> [action, action, action...]

### Server to Client ###
There are 5 parts to the data api allowing data to be transmitted without lots of added empty objects
Four are in app/data_api/{files.js} and one is in public/data_api/{file.js} so that it can be used in both directions 

	function data_package(){  
            this.turn_type  = '';    --> used after arriving at socket redirect package
            this.Player     = null;  --> Player object. (different for each player)
            this.Game_state = null;    --> all data used to create the next round
	}

        function Player(){
            this.id             = -1;  
            this.name           = '';
            this.socket         = socket;
            
            this.winner         = boolean;
            this.turn_data      = [];
            this.turn_complete  = boolean 
            this.color          = null
            this.actions        = [];  
            this.score          = {total_points: 0, victory_points: 0, road_length: 0, settlements: 0, cities: 0, longest_road: 0, largest_army: false};
            this.trading        = {sheep: false, grain: false, brick: false, lumber: false, ore: false, three: false}  
            this.cards          = new Cards();
            this.round_distribution_cards = new Cards();
            this.trading        = { sheep:false, ore:false, lumber:false, brick:false, grain:false, three:false };

        }

	function Action(){  
            this.action_type    = '';  
            this.action_result  = 2;
            this.action_data    = [];   
            this.boost_cards    = [];  
	}
  
	function Cards(){  
            this.resource_cards     = {'sheep':0, ...}; // total cards player has for this round
            this.dev_cards          = {'knight': 0, 'year_of_plenty': 0 ...};   
            this.victory_pt_cards   = {'library':false, 'longest_road':false...};  
        }

	function Game_state(){  
            this.players_data   = {id:0, name:'string', points: 7, color: '#123456'},{;  
            this.round_number   = 1;
            this.board_setup    = []; //carries all board information  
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

- id                   _> Players id number (also place id for game array)_
  - int      -> 0

- name
  - string   -> 'Craig'

- socket     _> A socket object_

-winner               _> Set to true when required conditions met.. triggers end game functions_
  - boolean  => false

-turn_complete        _> Set to true when a player finishes turn_
  - boolean  => false

-turn_data              _> holds all data for the current turn
  - array    -> []

- color
  - string   -> '#123456'

- score                 _> all score values for current player
  - object    -> {'total_points': 0, 'victory_points': 0, road_length :0; settlements: 0; cities: 0; 'longest_road': false, 'largest_army': false}

- actions               _> An array that holds all the turn actions to and from the server_

- cards                 _> A card object_

- round_distribution_cards _> A card object_

- trading              _> Set to true when settlement placed on a harbour_
  - object      -> { sheep:false, ore:false, lumber:false, brick:false, grain:false, three:false 

### The Game_state Object ###

- players_data          _> data about all players to populate ui
  - array    ->  [{id:0,name:'Craig', points:4, color:'#123456'} , {id:1,name:'Barry', points:2, color:'#654321'} ...]

- round_number
  - int      ->  0

- board_setup                _> Board object _

- dice_values               _> The two dice values for the turn_
  - array  -> [1,5]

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

- action_result:  _> to tell client whether action in previous turn was successful (i.e. 0 = win, 1 = tie, 2 = loss)_
  - int    ->  -1

- action_data will vary depending on action_type

- boost_cards  _> cards used to boost an action_
  - array     -> ['sheep','sheep','lumber']  _> allows boost_cards.length to determine winner

### The Cards Object ###

	created with: new Cards();

- resource_cards  _> these are all the cards in the Player object on the server side for use in the current turn
  - array     -> [{'sheep':2, 'lumber':0...}];

- dev_cards
  - array     ->  [{'knight': 0, 'year_of_plenty':0,... }]

- victory_pt_cards
  - array     ->  [{'longest_road':true, 'biggest_army: false, }]

### Example ###

    /**
     * Data Package examples
     */
    
    var Data_package = require('../app/shared/data_package.js');
    var Action = require('../public/data-api/action.js');
    var Cards = require('../public/data-api/cards.js');
    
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