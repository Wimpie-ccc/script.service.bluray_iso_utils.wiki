The BIUinfo.xml file is located at "BIUfiles/".

It contains all known info about the bluray disc.
````
## Header 

    <?xml version="1.0" encoding="utf-8"?>
    <directorydetails>
      <discdetails>
        <ID>
          <key1>sha-1 hash from unit_key_SO.inf</key1>
          <key2>sha-1 hash from id.bdmv</key2>
        </ID>
        <isofile>BIUfiles/disc_file_name.iso</isofile>
        <disclanguage lang="eng">
          video blocks (see later)
        </disclanguage>
        <disclanguage lang="ger">
          video blocks (see later)
        </disclanguage>
        <disclanguage lang="ita">
          video blocks (see later)
        </disclanguage>
        <disclanguage lang="spa">
          video blocks (see later)
        </disclanguage>
      </discdetails>
      <discdetails>
        info about other disc
      </discdetails>
    </directorydetails>


### 'directorydetails'
This is the root element.  This tag must be present.

### 'discdetails'
This is the root element of a disc.  This tag must be present.

### 'ID'
Contains the 2 hash keys that the addon uses to identify the disc. These tags can be empty.  
'key1' is a sha-1 hash of the "Unit_Key_SO.inf" file.  
'key2' is a sha-1 hash of the "id.bdmv" file.  

### 'isofile'
Contains the iso filename.  Includes always the "BIUfiles/" directory. This tag must be present. 

### 'disclanguage'
Has an attribute "lang" that contains the [ISO 639-3 code (with some exceptions)](https://github.com/Wimpie-ccc/script.service.bluray_iso_utils/blob/Develop/resources/lib/langcodes.py) for this disc language. This attribute would be 'ger' for a german user, 'fra for a french speaking user, 'ita' for an italian, 'eng' for an english speaking user, ...  
Inside this language block, all video's with their correct audio and subtitle streams are defined.  
There can be 1, up to 20+ of these language blocks, for each language (or country) a seperate block.  

## Video blocks
Here we specify for each video that is on the bluray all relevant data. Three types of video blocks are available:
- Movie video block
- Episode video block (for tv-shows)
- common video block (extras on the disc)

## Movie video block


    <disclanguage lang="fra">
      <video filename ="mymovie.strm" video_type="movie" dim="3D">
        <playlist>00001</playlist>
        <audiochannel>
          <original lang="eng">0</original>
          <dubbed lang="fra">1</dubbed>
        </audiochannel>
        <subtitlechannel lang="fra">1</subtitlechannel>
      </video>
      <video filename ="mymovie - dir cut.strm" video_type="movie" cut="Director's cut">
        <playlist>00002</playlist>
        <audiochannel>
          <original lang="eng">0</original>
          <dubbed lang="fra">1</dubbed>
        </audiochannel>
        <subtitlechannel lang="fra">0</subtitlechannel>
      </video>
      <video>
        Several common video blocks (extras on the disc, see later)    
      </video>
      <video>
        Several common video blocks (extras on the disc, see later)    
      </video>
      <video>
        Several common video blocks (extras on the disc, see later)    
      </video>
      <video>
        Several common video blocks (extras on the disc, see later)    
      </video>
    </disclanguage>


Disclanguage is "fra" (french) in this example.

### 'Video'
If the "video_type" attribute is "movie", then we have a movie video block.
We can have 2 types of movie video blocks:
- 'video_typ="movie"' --> This is the theatrical version
- 'video_typ="movie" cut="free text"' --> This is a special cut  

The special cut can be any free text. However, I would strongly advice to use following cuts:
- Director's cut
- Extended version
- Special edition
- Uncut
- Remastered
- Final cut
- Black & Chrome edition
- ...

The filename attribute contains the filename of the strm file (or the .BIUvideo.mp4 file).  

The dim attribut can be "3D" (for 3D movies) or "2D" (for 'normal'/2D movies). The addon assumes a 2D movie if no dim attribute is found.

### 'playlist'
Contains the correct .mpls file, must be 5 chars.

### 'audiochannel'
Numbering is from 0 to count-1.
Can be the following:

    <audiochannel lang="eng">2</audiochannel>

Means that an original english language audio stream (number 2) (= third one from the top) is available. There is no dubbed track on the disc for this disclanguage.  

    <audiochannel>
      <original lang="eng">0</original>
      <dubbed lang="fra">1</dubbed>
    </audiochannel>

Means that the original audio stream (production language) is english (stream 0), a dubbed french version is available as stream 1 (disclanguage is french).

    <audiochannel>
      <original lang="eng">
        <norm>0</norm>
        <desc_nar>1</desc_nar>              
      </original>
      <dubbed lang="dut">8</dubbed>
    </audiochannel>

Means that an original english audio track(norm tag, stream 0) and a descriptive narration english track (desc_nar tag, stream 1)  is available .  
And there is a dubbed dutch track on disc (stream 8) (disclanguage is dutch).  

Just let the dubbed tag away if no dubbed audio stream is available.

Commentary tracks with the director/actors/... are not visible here, they belong in the extras section.  

Always take the highest quality track (atmos over ac3, etc...) if there are 2 the same audio tracks.

Original language is always production language.   
Caution: Some discs (eg: [Gojira vs Desutoroia](http://www.bluray-disc.de/blu-ray-filme/godzilla-vs-destoroyah-blu-ray-disc) ) don't include the original audio stream (in this case: japanese). For a german user, original language would be then english, and dubbed language would be the german track.

### 'subtitlechannel'
Numbering is from 0 to count-1.
Can be the following:

    <subtitlechannel lang="swe">2</subtitlechannel>

Only an original audio track is available. The correct swedish subbtile stream for this original audio track is stream 2. no swedish dubbed audio version is on this disc (disclanguage is swedish).

    <subtitlechannel lang="fra">7</subtitlechannel>

This disc contains a non-french movie with a french subtitle stream (stream 7).  
There is also a dubbed french audio track available (is not shown in this example). We can use the same subtitle stream with this dubbed audio stream (if needed) (disclanguage is french).

    <subtitlechannel lang="eng">
      <norm>0</norm>
      <hear_imp>2</hear_imp>
      <for_lang>1</for_lang>
    </subtitlechannel>

This movie (original audio in english) has 3 english tracks. The 'normal' subtitles (norm tag), subtitles for the hearing impaired (hear_imp tag), and subtitles for spoken foreign languages (for_lang tag) (disclanguage is english).  

It's possible (but quite rare) that no subtitle track is available for your language. In that case, just leave the subtitlechannel xml element out. 

Commentary tracks with the director/actors/... are not visible here, they belong in the extras section.

### 'starttime'
Probably seldom used for movies. Just leave it out and the movie will start at the beginning.

    <starttime>00:00:05</starttime>

This movie starts with a 5 seconds time offset. Format: hh:mm:ss.

### 'stoptime'
Probably never used for movies. Just leave it out and the movie will play until the end of the stream.

    <stoptime>01:54:20</stoptime

This movie stops at timecode 1 hour, 54 minutes and 20 seconds. Format: hh:mm:ss.

## Episode video block

    <disclanguage lang="ita">
        <video filename="s02e04.strm" video_type="episode" cut="extended">
          <playlist>00006</playlist>
          <order>
            <disc>S02E04</disc>
            <aired>S02E03</aired>
          </order>
          <starttime>
            <plus__recap>02:15:12</plus__recap>
            <no_recap>02:16:03</no_recap>
          </starttime>
          <stoptime>03:01:23</stoptime>
          <audiochannel>
            <original lang="eng">0</original>
            <dubbed lang="ita">
              <norm>5</norm>
              <desc_nar>6</desc_nar>
            </dubbed>
          </audiochannel>
          <subtitlechannel lang="ita">
            <norm>8</norm>
            <hear_imp>9</hear_imp>
            <for_lang>10</for_lang>
          </subtitlechannel>
        </video>
        <video filename="s02e05.strm" video_type="episode">
          <playlist>00007</playlist>
          ...
        </video>
        ...
    </disclanguage>


###'Video'
If the "video_type" attribute is "episode", then we have a episode video block. We can have 2 types of episode video blocks:
- video_type="episode"  --> This is the normal, aired, version of the tv episode.
- video_type="episode" cut="extended"  --> This is the extended verion of this tv episode.   
What version will be used as episode, and what version will be an extras, is determined by the setting: 'use extended version if available'.  

The filename attribute contains the filename of the strm file (or the .BIUvideo.mp4 file).  


### 'playlist'
Same as in a movie video block.

### 'order'
disc order (disc tag): S01E12, format: SxxExx.  
aired order (aired tag): S01E08,format: SxxExx.   

### 'starttime'
Starttime of the episode. Some discs have all episodes appended to 1 big video. You can get the episodes out by using this (in cooperation with stoptime). If the tag is not included (or blank), then starttime is: 00:00:00. Format: hh:mm:ss.  

    <starttime>00:45:25</starttime>

This episode is part of 1 big video. It starts at 00:45:25 and has no recap intro.

    <starttime>
      <plus__recap>00:45:25</plus__recap>
      <no_recap>00:45:57</no_recap>
    </starttime>

This episode has a recap intro. If you want to see the recap with the episode, take the plus__recap tag time, else take the no_recap tag time. Format: hh:mm:ss.

### 'stoptime'
Usefull if all episodes are appended to 1 big video. Format: hh:mm:ss.

### 'audiochannel'
Same as in the movie video block.

### 'subtitlechannel'
Same as in the movie video block.

## Common video block (extras)
These video blocks contain all extras from the disc.

    <video filename="Gag reel.strm" video_type="season_extras|show_extras|movie_extras|trailer" pip="true|false" description="Gag reel">
      <playlist>00007</playlist>
      <starttime></starttime>
      <stoptime></stoptime>
      <audiochannel></audiochannel>
      <subtitlechannel></subtitlechannel>
    </video>

###'Video'
If the "video_type" attribute is "season_extras" or "show_extras" or "movie_extras", then we have a extras video block. We can have 5 types of extras video blocks:
- video_type="season_extras"  --> This is a tv episode extras, goes in the season extras folder.
- video_type="show_extras"  -->  This is a tv episode extras, goes in the show extras folder. 
- video_type="movie_extras"  -->  This is a movie extras, goes in the extras folder.   
- video_type = "trailer" --> A trailer, goes beside the movie, will always get 'movie-trailer.strm' filename.
- video_type = "NYI" --> Some feature on the disc that Kodi can not (yet?) play. Please input it in the xml file, it could later be supported.

All extras can have the attribute pip="true|flase". Pip="false" if the pip attribute is not specified. Kodi does not yet support pip, but we set this attribute if the videofile contains 2 videostreams. The smallest will be put inside the biggest videostream (height/width).  

All extras must have the description attribute. This text is used as filename (+.strm).

The filename attribute contains the filename of the strm file (or the .BIUvideo.mp4 file).  


### 'playlist'
Same as in the movie video block.

### 'starttime'
Same as in the episode video block.

### 'stoptime'
Same as in the episode video block.

### 'audiochannel'
Same as in the movie video block.

### 'subtitlechannel'
Same as in the movie video block.

# Special characters in XML

Please escape (replace) folowing characters (XML specification):

    "<" into &lt;    
    ">" into &gt;    
    "&" into &amp;    
    """ into &quot;    
    "'" into &apos;    

