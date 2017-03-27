These are known problems:

- The addon only works from the 'movie', 'tv shows' and 'videos' location. It does not work from the home screen (recently added ..., unwatched ..., random ..., in progress ..., ....). This is because those are containers, and they don't have listitems (which the addon needs). Could be solved with a "xbmc.player.getPlayingStrmFile".

- Sometimes the addon doesn't start playing the .mpls file. Trying a second time almost always works. This is caused by, I think, a race condition while populating the listitems. Most of the time the listitems get populated, but sometimes not.

- Trailer doesn't play from the info screen ('play', 'trailer', 'your rating', "show fanart', 'same director', ...), but plays the mean movie instead. Selecting the trailer .strm file (movie-trailer.strm) does play the trailer when selected through "videos".

