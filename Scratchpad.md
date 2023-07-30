## Random Stuff 

* access should be restricted, and should be shareable
* accessories like jewelry, shoes, bags
* suggestions for accessorizing
* “piles” of clothes divided by intent like work clothes, party, trips
* for online items, extract a photo from the link
* “discard” option and pile
* maybe integrate with a clothes donation NGO 

## Definition
* wardrobe: a collection of items, outfits based on location
* items: an atomic unit of wardrobe. 
Topwear -> T-Shirts, Shirts(casual, formal), Sweatshirts, jackets, blazers, kurtis(long and short), kurtas(long and short), dresses(mini, midi, maxi), tops, shrugs; 
Bottomwear -> Pyjamas, jeans, trousers, skirts, shorts, pants, plazzos, salwar, chudidaar, track pants ; 
Full body -> Sarees, Jump suits, lehnga ;
Innerwear -> underwears, under shirt, tank tops, bras;
Footwear -> shoes(casual, formal, sports), andals, heels, flip flops, ballerinas, boots, socks;
Accessories -> sunglasses, earrings, bracelets, necklaces, watches, bags, dupatta, caps, rings, anklets
* item level categories -> time: day/night, season: summer/winter/spring/monsoon, occasion: festive/work/party/active/casual, status: laundry, ready, discarded, tags: generic user modifiable 
* outfits: combination of one or more items
* event: a bucket of days

## Basic Intent 
Manage entire wardrobe digitally
* crud items
* item correlation suggestions
* sharing items
* create outfits

## User Stories
* Sign in/ sign up -> using mail(phone and oauth in MLP)
* Create wardrobe -> name, location
* Create item -> wardrobe, name, image(self uploaded/ linked), category, size, material, time, season, occasion, tags, colors
* Create outfits with suggestions(toggled) -> Outfit name, time, season, occasion, tags, topwear, bottomwear, accessories, footwear
* search outfits/items based on filters(based on status too of individual items)
* Share Items/wardrobes/outfits -> share as an ecommerce listing with only logged in users under allow list configurable per item/wardrobe/outfit
* Add connections using usernames/emails/phone
* Associate outfits/items -> datetime on calendar
