### Favorites
``` ruby
class User < ActiveRecord::Base
  acts_as_marker
end
class Food < ActiveRecord::Base
  markable_as :favorite
end
class Drink < ActiveRecord::Base
  markable_as :favorite
end

jonh = User.find_by_name 'John'
carl = User.find_by_name 'Carl'

pizza = Food.find_by_name 'Pizza'

cake = Food.find_by_name 'Cake'
cola = Drink.find_by_name 'Cola'


jonh.mark_as_favorite [ pizza, cola ]
john.favorite_foods # => [ pizza ]
john.favorite_drinks # => [ cola ]

john.favorite_foods << cake
john.favorite_foods # => [ pizza, cake ]

john.favorite_foods.delete pizza
john.favorite_foods # => [ cake ]

carl.set_mark :favorite, pizza

pizza.users_have_marked_as_favorite # => [ john, carl ]
Food.marked_as :favorite # => [ pizza, cake ]
Food.marked_as :favorite, :by => carl # => [ pizza ]
```
### Friends
``` ruby
class User < ActiveRecord::Base
  acts_as_marker
  markable_as :friendly, :by => :user
end

john = User.find_by_name 'John'
carl = User.find_by_name 'Carl'

john.friendly_users << carl
carl.friendly_users << john
```
### Followers
``` ruby
class User < ActiveRecord::Base
  acts_as_marker
  markable_as :following, :by => :user
end

john = User.find_by_name 'John'
carl = User.find_by_name 'Carl'

carl.mark_as :following, john
john.following_users # => [ carl ]
```
### Restricted access to markables
``` ruby
class Boy < ActiveRecord::Base
  acts_as_marker
end
class Girl < ActiveRecord::Base
  acts_as_marker
end

class Car < ActiveRecord::Base
  markable_as :driving, :by => :boy
end
class Dress < ActiveRecord::Base
  markable_as :wearing, :by => :girl
end

john = Boy.find_by_name 'John'
sally = Girl.find_by_name 'Sally'

ferrari = Car.find_by_name 'Ferrari'
red_dress = Dress.find_by_name 'Red Dress'

john.driving_cars << ferrari # ok
sally.wearing_dresses << red_dress # ok

john.driving_cars << red_dress # error
sally.wearing_dresses << ferrari # error
john.wearing_dresses # error
sally.set_mark :driving, ferrari # error
```
