# Form Action
If you need to click, fill, submit or clean an element or a list of elements, just go naturally for it.

### Fill
`fill("input").with("bar")` or `$("input").text("bar")` will fill all the elements with tag input with "bar".

`fill("input").with("myLogin","myPassword")` will fill the first element of the input selection with myLogin, the second with myPassword. If there is a third input, the last value (myPassword) will be repeated over and over.

Don't forget, only the visible field will be modified. It simulates your action in a browser !

#### Click
`click("#create-button")` is equivalent to `$("#create-button").click()`.

It will click on all the visible fields returned by the search.

#### Clear
`clear("#create-button")` is equivalent to `$("#create-button").clear();`

It will clear  all the visible fields returned by the search.

#### Submit
`submit("#create-button")` is equivalent to `$("#create-button").submit();`

It will submit all the visible fields returned by the search.
