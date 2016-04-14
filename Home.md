# EventFinda Ruby wiki

## Usage
To start using the gem, you should get a developer account (free) from EventFinda's website: http://www.eventfinda.co.nz/api/v2/index

EventFinda will provide you with a `username/password` pair so you can use it from now on.

### 1. Events

Create a new filter instance to retrieve `Events` like this:

```ruby
auth   = { username: "jhon", password: "123123abcabc" }
filter = EventFindaRuby::Events.new(auth)
```

and then call API methods to retrieve events.

#### 1.1 API Methods
All methods are `chainable`, they can be applied one after another to conform the desired request.

API methods available to interact with the `Events` resource so far are:

To retrieve `free` events:
```ruby
filter.by_free
```

To retrieve `featured` events:

```ruby
filter.by_featured
```

To retrieve `free` and `featured` events:

```ruby
filter.by_free.by_featured
```

To retrieve events with `prices` between $25 and $50:

```ruby
filter.by_price_min(25).by_price_max(50)
```

To retrieve events starting on `2016-05-22` and finishing `2016-10-28`:

```ruby
filter.by_start_date("2016-05-22").by_end_date("2016-10-28")
```

Once applied all the filters you need, make the API call to get the events:

```ruby
filter.results
```

More information about filters and its own requirements can be found here: http://www.eventfinda.co.nz/api/v2/events

### 2. Artists

Create a new filter instance to retrieve `Artists` like this:

```ruby
auth   = { username: "jhon", password: "123123abcabc" }
filter = EventFindaRuby::Artists.new(auth)
```

and then call API methods to retrieve artists.

#### 2.1 API Methods
All methods are `chainable`, they can be applied one after another to conform the desired request.

API methods available to interact with the `Artists` resource so far are:

To retrieve artists by a `category_id` or multiple ids:

```ruby
filter.by_category("25")
filter.by_category("25,28,35")
```

To retrieve artists by a `category_slug` or multiple category slugs:

```ruby
filter.by_category_slug("punk")
filter.by_category_slug("punk,rock,blues,hip-hop-rap")
```

Once applied all the filters you need, make the API call to get the artists:

```ruby
filter.results
```

More information about filters and its own requirements can be found here: http://www.eventfinda.co.nz/api/v2/artists

### 3. Categories

Create a new filter instance to retrieve `Categories` like this:

```ruby
auth   = { username: "jhon", password: "123123abcabc" }
filter = EventFindaRuby::Categories.new(auth)
```

and then call API methods to retrieve categories.

#### 3.1 API Methods
All methods are `chainable`, they can be applied one after another to conform the desired request.

API methods available to interact with the `Categories` resource so far are:

To retrieve categories which are a descendent of this `category_id` or multiple ids:

```ruby
filter.by_category("67")
filter.by_category("67,39,125")
```

To retrieve categories which are a descendent of the category specified by this `category_slug` or multiple slugs:

```ruby
filter.by_category_slug("outdoor")
filter.by_category_slug("outdoor,bar,alternative")
```

Once applied all the filters you need, make the API call to get the categories:

```ruby
filter.results
```

More information about filters and its own requirements can be found here: http://www.eventfinda.co.nz/api/v2/categories

### 4. Locations

Create a new filter instance to retrieve `Locations` like this:

```ruby
auth   = { username: "jhon", password: "123123abcabc" }
filter = EventFindaRuby::Locations.new(auth)
```

and then call API methods to retrieve locations.

#### 4.1 API Methods
All methods are `chainable`, they can be applied one after another to conform the desired request.

API methods available to interact with the `Locations` resource so far are:

To retrieve `featured` locations:

```ruby
filter.by_featured
```

To retrieve locations and their N child locations associated:

```ruby
filter.with_level(5)
```

To retrieve locations which are a descendent of this `location_id` or multiple ids:

```ruby
filter.by_location("25")
filter.by_location("25,28,35")
```

To retrieve locations by a `location_slug` or multiple location slugs:

```ruby
filter.by_location_slug("auckland")
filter.by_location_slug("auckland,auckland-central,panmure")
```

To retrieve locations based on their `latitude/longitude` (this filter only makes sense if you also specify the `sort_by` and/or `by_radius` filters:

```ruby
filter.by_point("-36.84846,174.763332").sort_by("distance")
```

To retrieve locations sorted by `popularity`:

```ruby
filter.sort_by("popularity")
```

To retrieve locations based on their `distance` to a point (this filter only makes sense if `by_point` filter is applied):

```ruby
filter.by_point("-36.84846,174.763332").sort_by("distance")
```

To retrieve locations within `N` kilometers from a given `point`:

```ruby
filter.by_point("-36.84846,174.763332").by_radius(N)
```

To retrieve locations which are (or not) marked as `venue`:

```ruby
filter.by_venue("true")  # locations marked as 'venue'
filter.by_venue("false") # locations not marked as 'venue'
```

Once applied all the filters you need, make the API call to get the locations:

```ruby
filter.results
```

More information about filters and its own requirements can be found here: http://www.eventfinda.co.nz/api/v2/locations

## Common API methods

These are API methods available for all resources.

To retrieve resources containing `any` of these keywords `["fun", "cinema", "outdoor"]`:

```ruby
filter.by_keywords_or(["fun", "cinema", "outdoor"])
```

To retrieve resources containing `all` of these keywords `["beach", "music", "free"]`:

```ruby
filter.by_keywords_and(["beach", "music", "free"])
```

To setup your `own keywords logic`:

```ruby
filter.by_query("(fun+AND+music+AND+beach)+OR+beach")
```

By default, API is returning `20 results tops` on each request. Less results can be retrieved like this:

```ruby
filter.by_rows(15)
```

More information about common API methods can be found here: http://www.eventfinda.co.nz/api/v2/endpoints

## Response
The response format is JSON by default. It can be changed to XML like this:

```ruby
filter.with_extension("xml")
```

Results are provided as an array of objects with the following structure (JSON):

```ruby
filter = EventFindaRuby::Events.new(auth)
filter.results
=> [
  { "id": 353192,
    "url": "http://www.eventfinda.co.nz/2016/resene-rainbow-run/new-plymouth",
    "url_slug": "2016/resene-rainbow-run/new-plymouth",
    "name": "Resene Rainbow Run: SOLD OUT",
    "presented_by": "",
    "description": "London, Glasgow, Sydney, Abu Dhabi, Melbourne, Queenstown, and now Taranaki! There's nothing else like it in Taranaki! Get together with your friends, family and colleagues to participate in Taranaki’s first ever ...",
    "datetime_start": "2016-04-10 11:00:00",
    "datetime_end": "2016-04-10 15:00:00",
    "location_summary": "Coastal Walkway, New Plymouth",
    "address": "New Plymouth Foreshore, New Plymouth",
    "is_free": false,
    "is_featured": true,
    "is_cancelled": false,
    "restrictions": "All Ages",
    "point": {
      "lat": -39.0594,
      "lng": 174.0513
    },
    "username": "lisarhx",
    "timezone": "Pacific/Auckland",
    "location": {...},
    "category": {...},
    "datetime_summary": "Sun 10 Apr",
    "sessions": {...},
    "ticket_types": {...},
    "artists": {...},
    "web_sites": {...},
    "images": {...}
  },..
]
```

For the sake of the example here, **location**, **category**, **sessions**, **ticket_types**, **artists**, **websites** and **images** keys contain more information related with the event that are not displayed above.

## Modularity

This gem allow developers to query `Events`, `Artists`, `Categories` and `Locations` resources from the EventFinda API:

```ruby
filter = EventFindaRuby::Events.new(auth)
```

```ruby
filter = EventFindaRuby::Artists.new(auth)
```

```ruby
filter = EventFindaRuby::Categories.new(auth)
```

```ruby
filter = EventFindaRuby::Locations.new(auth)
```
## Implementation

Setting up this gem to work is really easy. Even more if you use `has_scope` gem:
```ruby
class EventsController < ApplicationController

  has_scope :by_free,        as: :free,        type: :boolean
  has_scope :by_featured,    as: :featured,    type: :boolean
  has_scope :by_price_min,   as: :price_min
  has_scope :by_price_max,   as: :price_max
  has_scope :by_keywords_or, as: :keywords_or, type: :array

  helper_method :collection

  def index
  end

  private

  def auth
    {
      username: Rails.application.config.finda_user_name,
      password: Rails.application.config.finda_password
    }
  end

  def collection
    @collection ||= events_filter.results
  end

  def events_filter
    @events_filter ||= apply_scopes(filter)
  end

  def filter
    @filter ||= EventFindaRuby::Events.new(auth)
  end
end
```

## Development

Questions or problems? Please post them on the [issue tracker](https://github.com/juanroldan1989/event_finda_ruby/github/issues). You can contribute changes by forking the project and submitting a pull request. You can ensure the tests are passing by running `bundle` and `rake`.

## License

[MIT](http://opensource.org/licenses/MIT)