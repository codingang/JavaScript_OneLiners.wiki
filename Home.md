Welcome to the JavaScript_OneLiners wiki!

The function Array.prototype.some can be used to iterate over an array, testing each element of that array against a supplied predicate, and returning true as soon as the predicate returns true.

var not_A = array.some(function(s) {
   return s !== 'a';
});
If the predicate returns false for every element in the array then the eventual return value of .some is also false.

You can also use Array.prototype.every which has the opposite behaviour - it returns false as soon as any predicate test fails, and only returns true if the predicate returns true for every element of the array:

var all_A = array.every(function(s) {
    return s === 'a';
});
Using Array.prototype.filter is inefficient, since it is required to test every single element in the array with no opportunity to terminate early as soon as a contra-indicating result is found.