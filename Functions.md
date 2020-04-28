**##Functions Explained**

_setScoresOrder(order orderToArrange)_

Sets the order in whitch the list of scores will be arranged. The list of scores updates after every "set","add","insert" and "modify" function.

_addScore(string name, float value)_

Adds a score to the list, asigns the parameters as name and value.

_addScore(score newScore)_

Adds a score (parameter) to the list.

_addScore(string playerName)_

Adds a score to the list. The name will be equal to the parameter and the value will be set as the default value

_addScore(float value)_

Adds a score to the list. The value will be equal to the parameter and the name will be set as the default name

_insertScore(int pos, string playerName, float value)_

Inserts a score in the position "pos" of the list. The name and value will be equal to the parameters playerName and value. 

_insertScore(int pos, string playerName)_

Inserts a score in the position "pos" of the list. The name will be equal to the parameter playerName and the value will be set to the default value. 

_insertScore(int pos, float value)_

Inserts a score in the position "pos" of the list. The value will be equal to the parameter value and the name will be set to the default name. 

_getScoresOrder()_

Returns the order in whitch the list of scores is being arranged.

_getScore(int position)_

Returns a score in a position "position".

_getScoreValue(int position)_

Returns the value of a score in a position "position".

_getScoreName(int position)_

Returns the name of a score in a position "position".

_getScoreValueFromName(string name)_

Returns the value of a score with a name equal to the parameter "name"

_getScoreCount()_

Returns the size of the list. This will always be equal to the amount of scores in the list.

_getScoresListCopy()_

Returns a copy of the list.

_getScoresListCopy(order orderToArrange)_

Returns a copy of the list rearranged in an order "orderToArrange". This order will not modify the original list order.

_extractScoreInPos(int pos)_

Deletes from the list and returns a score in a position "pos". The list will rearrange (and resize) so there is no empty positions.

_extractScoreWithName(string name)_

Deletes from the list and returns a score with a name equal to the parameter "name". The list will rearrange (and resize) so there is no empty positions. If there is more than one scores with the target name only one will be extracted (the last one).

_modifyScoreInPos(int pos, string newName, float newVal)_

Modifies a score in a position "pos". Changes its name and value to be equal to the parameters "newName" and "newVal" respectively.
 
_modifyScoreInPos(int pos, float newVal)_

Modifies a score in a position "pos". Changes its value to be equal to the parameter "newVal".

_modifyScoreInPos(int pos, string newName)_

Modifies a score in a position "pos". Changes its name to be equal to the parameter "newName".

_modifyScoreWithName(string currentName, string newName, float newVal)_

Modifies a score with a name equal to the parameter "currentName". Changes its name and value to be equal to the parameters "newName" and "newVal" respectively.

_modifyScoreWithName(string currentName, float newVal)_

Modifies a score with a name equal to the parameter "currentName". Changes its value to be equal to the parameter " and "newVal".

_modifyScoreWithName(string currentName, string newName)_

Modifies a score with a name equal to the parameter "currentName". Changes its name to be equal to the parameter "newName".

_clearScores()_

Resets the lists (Erase all the scores in the list and sets its size to 0).