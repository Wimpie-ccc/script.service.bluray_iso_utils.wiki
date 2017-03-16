I recommend these settings:

`
      <advancedsettings>
        <cache>
          <buffermode>1</buffermode>
          <memorysize>139460608</memorysize>
          <readfactor>30</readfactor>
        </cache>
        <video>
          <trailermatching>
            <!-- This regexp will match moviename_Trailer.avi -->
            <regexp>(.*?)(-trailer)(\.[^.]+)$</regexp>
          </trailermatching>
          <excludefromscan>
            <regexp>movie-trailer.strm</regexp>
            <regexp>Extras</regexp>
            <regexp>.BIUfiles</regexp>
            <regexp>BIUfiles</regexp>
          </excludefromscan>
          <excludetvshowsfromscan>
            <regexp>Extras</regexp>
            <regexp>.BIUfiles</regexp>
            <regexp>BIUfiles</regexp>
          </excludetvshowsfromscan>
        </video>
      </advancedsettings>
`    
