1) Munurinn lyggur í því að web services geta nýtt sér ýmsa máta, m.a. HTTP, SOAP og fleira til að senda beiðnir, en APIs geta notað hvaða máta sem er til að gera það, C++, java og fleira

2) Json `{
  "crust": "original",
  "toppings": ["cheese", "pepperoni", "garlic"],
  "status": "cooking",
  "customer": {
    "name": "Brian",
    "phone": "573-111-1111"
  }
}`

XML `<order>
    <crust>original</crust>
    <toppings>
        <topping>cheese</topping>
        <topping>pepperoni</topping>
        <topping>garlic</topping>
    </toppings>
    <status>cooking</status>
    <custname>Brian</custname>
    <custphone>573-111-1111</custphone>
</order>`

3) Physical lagið er byggt til að meðhöndla hrá gögn með "physical" tengingu. Data-link lagið meðhöndlar tengingu og færslu gagna milli tvemur "nodes" svo lög fyrir ofan fyrstu tvö geta nýtt þau án error-a. Network lagið stjórnar subnetinu og ákveður útfrá server stöðu í hvaða röð hlutir gerast, stjórnar hraða beiðnum notenda o.fl. Transport lagið stjórnar að gögn eru sent í réttri röð, án error-a eða endurtekninga til annarra geymslu-miðla. Session-lagið leyfir tengingu milli tveggja eða fleiri forrita sem keyra á mismunandi stöðum eða hraða. Application lagið gerir notendum og tölvum kleyft að tengjast og nýta sér vefræn forrit eða functions

4) Restful API er API sem eru byggð til að nota HTTP til að senda GET, PUT, POST og DELETE beiðnir

--Verklegt--

7) 
{
  "id": 13158665,
  "created_at": "2011/04/06 15:37:43 +0000",
  "user_id": 3699101,
  "duration": 18109,
  "commentable": true,
  "state": "finished",
  "sharing": "public",
  "tag_list": "soundcloud:source=iphone-record",
  "permalink": "munching-at-tiannas-house",
  "description": null,
  "streamable": true,
  "downloadable": true,
  "genre": null,
  "release": null,
  "purchase_url": null,
  "label_id": null,
  "label_name": null,
  "isrc": null,
  "video_url": null,
  "track_type": "recording",
  "key_signature": null,
  "bpm": null,
  "title": "Munching at Tiannas house",
  "release_year": null,
  "release_month": null,
  "release_day": null,
  "original_format": "m4a",
  "original_content_size": 10211857,
  "license": "all-rights-reserved",
  "uri": "http://api.soundcloud.com/tracks/13158665",
  "permalink_url": "http://soundcloud.com/user2835985/munching-at-tiannas-house",
  "artwork_url": null,
  "waveform_url": "http://w1.sndcdn.com/fxguEjG4ax6B_m.png",
  "user": {
    "id": 3699101,
    "permalink": "user2835985",
    "username": "user2835985",
    "uri": "http://api.soundcloud.com/users/3699101",
    "permalink_url": "http://soundcloud.com/user2835985",
    "avatar_url": "http://a1.sndcdn.com/images/default_avatar_large.png?142a848"
  },
  "stream_url": "http://api.soundcloud.com/tracks/13158665/stream",
  "download_url": "http://api.soundcloud.com/tracks/13158665/download",
  "playback_count": 0,
  "download_count": 0,
  "favoritings_count": 0,
  "comment_count": 0,
  "attachments_uri": "http://api.soundcloud.com/tracks/13158665/attachments"
}


8) Latitude: 64.141348, Longitude: -21.924934