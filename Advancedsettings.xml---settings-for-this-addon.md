I recommend these settings:


      <advancedsettings>
        <video>
          <trailermatching>
            <!-- This regexp will match movie-trailer.ext -->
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

