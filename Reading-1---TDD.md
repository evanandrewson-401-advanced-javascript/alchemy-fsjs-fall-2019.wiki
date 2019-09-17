# What is TDD?

TDD stands for test driven development. It's a process for writing code that minimizes bugs and promotes good, reusable code. You start by writing tests and then writing the code to pass the tests.

## Steps

There are three steps in TDD. First, you write a test and make sure it fails. Then you write the simplest code to make the test pass. Finally, you refactor/rewrite the code to ensure that the test passes for all cases. This can be summarized as red, green, refactor. 

## Example from https://jrsinclair.com/articles/2016/gentle-introduction-to-javascript-tdd-intro/

Here is some sample code for the three steps, taken from an article by James Sinclair.

1. Red - fails because the function is not yet defined.

` var FlickrFetcher = require('./flickr-fetcher.js');`

 `describe('#photoObjToURL()', function() {`
     `it('should take a photo object from Flickr and return a string', function() {`
         `var input = {`
             `id:       '24770505034',`
             `owner:    '97248275@N03',`
             `secret:   '31a9986429',`
             `server:   '1577',`
             `farm:     2,`
             `title:    '20160229090898',`
             `ispublic: 1,`
             `isfriend: 0,`
             `isfamily: 0`
         `};`
         `var expected = 'https://farm2.staticflickr.com/1577/24770505034_31a9986429_b.jpg';`
         `var actual = FlickrFetcher.photoObjToURL(input);`
         `expect(actual).to.eql(expected);`
     `});`
`> });`

2. Green - passes with the most simple code, returning the expected result in the associated exported function

`var FlickrFetcher;`

`FlickrFetcher = {`
    `photoObjToURL: function() {`
        `return 'https://farm2.staticflickr.com/1577/24770505034_31a9986429_b.jpg';`
    `}`
`};`

3. Refactor - passes for all cases

`// flickr-fetcher.js`
`FlickrFetcher = {`
    `photoObjToURL: function(photoObj) {`
        `return 'https://farm' + photoObj.farm + '.staticflickr.com/' + photoObj.server + '/' + photoObj.id + '_' +`
            `photoObj.secret + '_b.jpg';`
    `}`
`};`