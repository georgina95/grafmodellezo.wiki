# Deploying changes to the model
1.	Modify schema.cds
2.	cd to project root
3.	cds build

# Entities
## Tweets
Attributes:
* id (key)
* created_at
* text
* sensitive
* place_id
* user_id

Links:
* place
* user
* hashtags
* mentions

## Users
Attributes:
* id (key)
* created_at
* name
* full_name
* description
* followers_count
* statuses_count
* location

Links:
* tweets

## Hashtags
Attributes:
* text (key)
* tweet_id (key)

Links:
* tweets

## Mentions
Attributes:
* mentioned_user_id (key)
* tweet_id (key)

Links:
* tweet
* mentioned

## Places
Attributes:
* id (key)
* name
* full_name
* country
* country_code
* place_type

Links:
* tweets