# RaceGameRater

RaceGameRater is a website for people to review and discuss different racing simulators. A normal user can write reviews for games and  also comment on other reviews. You can view all reviews as one list and dynamically search single reviews among them. You can also view one publisher or game individually and see all reviews associated with them. My focus was mostly in the frontend to make it smooth and easy to use. 

Because authentic racing games aren't so frequent, only an admin can add platforms, publishers or games. This way it's easier to keep the database clean. Admin can also remove any review or comment made by any user. Right now there are no way to ban an user so creating that would be the next step from developers point of view. 

The backend logic is a pretty straight forward REST interface so there isn't many unit tests. I used RSpec and Capybara to make test with. There are couple of unit tests to test backend validations but mostly tests are UI tests done using Capybara. The tests are pretty much covering adding things and showing stuff from database. Couple of them also test that rights to add data is working correctly, for example user not being able to delete anything etc. This could also be a future development that an user could be able to delete it's own reviews or comments. I considered using Travis as my CI tool but ran a bit short on time so decided to scrap it because getting UI tests to work there would have taken some time.

Platforms are changing so slowly and almost every sim is made to only one platform so only admin can view and manipulate platforms. 

Some sort of pagination should also be implemented. Now it only shows 30 first results from reviews according to sorting but it still loads them all and they can be searched even if they are outside the top 30. Caching is also in my to do-list. At the moment there is no password change or reset functionality either.

  

[Hours used](https://github.com/ConstantKrieg/gamerater/blob/master/dokumentaatio/tuntipaivakirja.pdf)

## Class diagram is the following
![class_diagram](https://github.com/ConstantKrieg/gamerater/blob/master/dokumentaatio/class_diagram_racegamerater.png?raw=true)