# Actions Custom String Condtions
The actions system (not the actions UI) allows you to compare two arbitrary strings instead of using an argument and component(s). This means you can check the value of settings or other substitutions which you can't compare normally.

As of DMDirc 0.6.3m2, this behaviour isn't exposed in the user interface for actions, so you will need to edit the files manually in order to use this functionality.

A custom string condition will look something similar to the following:

    condition 0:
      argument=-1
      starget=$test1
      target=$test2
      comparison=STRING_EQUALS
This condition will compare the values of the test1 and test2 settings (in the actions domain) and only pass if the values are equal. It's worth noting that if the settings don't exist, the names will be left as-is; that is, if actions.test1 is set to “foo” and actions.test2 doesn't exist, the comparison will be between “foo” and “$test2”.