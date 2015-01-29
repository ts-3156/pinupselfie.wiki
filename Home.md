Memo
----

```
# Twitter::Media::Photo#attrs
{
  :id => 558638423188045824,
  :id_str => "558638423188045824",
  :indices => [139, 140],
  :media_url => "http://pbs.twimg.com/media/B8Cur6QCAAA0XCn.jpg",
  :media_url_https => "https://pbs.twimg.com/media/B8Cur6QCAAA0XCn.jpg",
  :url => "http://t.co/B1kmdEDVCT",
  :display_url => "pic.twitter.com/B1kmdEDVCT",
  :expanded_url => "http://twitter.com/MacheVariety/status/558638424111194112/photo/1",
  :type => "photo",
  :sizes => {:medium => {:w => 600, :h => 342, :resize => "fit"},
             :thumb => {:w => 150, :h => 150, :resize => "crop"},
             :large => {:w => 631, :h => 360, :resize => "fit"},
             :small => {:w => 340, :h => 193, :resize => "fit"}},
  :source_status_id => 558638424111194112,
  :source_status_id_str => "558638424111194112",
  :source_user_id => 147464331,
  :source_user_id_str => "147464331"
}
```

### About specifying media size

https://dev.twitter.com/overview/api/entities-in-twitter-objects

```
# Tweet
{
  :created_at => "Fri Jan 23 12:10:30 +0000 2015",
  :id => 558597642213552129,
  :id_str => "558597642213552129",
  :text => "#動画クラブ http://t.co/CWvBTXJt5k",
  :source =>
    "<a href=\"http://twitter.com/download/iphone\" rel=\"nofollow\">Twitter for iPhone</a>",
  :truncated => false,
  :in_reply_to_status_id => nil,
  :in_reply_to_status_id_str => nil,
  :in_reply_to_user_id => nil,
  :in_reply_to_user_id_str => nil,
  :in_reply_to_screen_name => nil,
  :user =>
    {:id => 2613130723,
     :id_str => "2613130723",
     :name => "富永一葉 4月First♡DVD発売",
     :screen_name => "0612kazuha",
     :location => "",
     :profile_location => nil,
     :description =>
       "マシュマロ系ふにふに女子(｡-_-｡)テレビ『真夜中のおバカ騒ぎ』10月出演、11月継続出演させてもらいました♡新参者ですが応援してくれると嬉しいです‼︎動画クラブエントリー中！騙されないで右目の下にホクロだよアプリで反転。リプは気まぐれデス。あなたも今日からMy Family♡",
     :url => "http://t.co/hvgy7wpJH1",
     :entities =>
       {:url =>
          {:urls =>
             [{:url => "http://t.co/hvgy7wpJH1",
               :expanded_url => "http://s.ameblo.jp/kazunyannn",
               :display_url => "s.ameblo.jp/kazunyannn",
               :indices => [0, 22]}]},
        :description => {:urls => []}},
     :protected => false,
     :followers_count => 2980,
     :friends_count => 1727,
     :listed_count => 69,
     :created_at => "Wed Jul 09 07:22:27 +0000 2014",
     :favourites_count => 996,
     :utc_offset => nil,
     :time_zone => nil,
     :geo_enabled => true,
     :verified => false,
     :statuses_count => 7539,
     :lang => "ja",
     :contributors_enabled => false,
     :is_translator => false,
     :is_translation_enabled => false,
     :profile_background_color => "C0DEED",
     :profile_background_image_url =>
       "http://abs.twimg.com/images/themes/theme1/bg.png",
     :profile_background_image_url_https =>
       "https://abs.twimg.com/images/themes/theme1/bg.png",
     :profile_background_tile => false,
     :profile_image_url =>
       "http://pbs.twimg.com/profile_images/544852199675674625/TXvth8C9_normal.jpeg",
     :profile_image_url_https =>
       "https://pbs.twimg.com/profile_images/544852199675674625/TXvth8C9_normal.jpeg",
     :profile_banner_url =>
       "https://pbs.twimg.com/profile_banners/2613130723/1417774318",
     :profile_link_color => "0084B4",
     :profile_sidebar_border_color => "C0DEED",
     :profile_sidebar_fill_color => "DDEEF6",
     :profile_text_color => "333333",
     :profile_use_background_image => true,
     :default_profile => true,
     :default_profile_image => false,
     :following => false,
     :follow_request_sent => false,
     :notifications => false},
  :geo => nil,
  :coordinates => nil,
  :place => nil,
  :contributors => nil,
  :retweet_count => 8,
  :favorite_count => 33,
  :entities =>
    {:hashtags => [{:text => "動画クラブ", :indices => [0, 6]}],
     :symbols => [],
     :user_mentions => [],
     :urls => [],
     :media =>
       [{:id => 558597635670413312,
         :id_str => "558597635670413312",
         :indices => [7, 29],
         :media_url => "http://pbs.twimg.com/media/B8CJlw6CEAA1f7n.jpg",
         :media_url_https => "https://pbs.twimg.com/media/B8CJlw6CEAA1f7n.jpg",
         :url => "http://t.co/CWvBTXJt5k",
         :display_url => "pic.twitter.com/CWvBTXJt5k",
         :expanded_url =>
           "http://twitter.com/0612kazuha/status/558597642213552129/photo/1",
         :type => "photo",
         :sizes =>
           {:small => {:w => 340, :h => 453, :resize => "fit"},
            :large => {:w => 720, :h => 960, :resize => "fit"},
            :medium => {:w => 600, :h => 800, :resize => "fit"},
            :thumb => {:w => 150, :h => 150, :resize => "crop"}}}]},
  :extended_entities =>
    {:media =>
       [{:id => 558597635670413312,
         :id_str => "558597635670413312",
         :indices => [7, 29],
         :media_url => "http://pbs.twimg.com/media/B8CJlw6CEAA1f7n.jpg",
         :media_url_https => "https://pbs.twimg.com/media/B8CJlw6CEAA1f7n.jpg",
         :url => "http://t.co/CWvBTXJt5k",
         :display_url => "pic.twitter.com/CWvBTXJt5k",
         :expanded_url =>
           "http://twitter.com/0612kazuha/status/558597642213552129/photo/1",
         :type => "photo",
         :sizes =>
           {:small => {:w => 340, :h => 453, :resize => "fit"},
            :large => {:w => 720, :h => 960, :resize => "fit"},
            :medium => {:w => 600, :h => 800, :resize => "fit"},
            :thumb => {:w => 150, :h => 150, :resize => "crop"}}}]},
  :favorited => false,
  :retweeted => false,
  :possibly_sensitive => false,
  :lang => "und"
}
```