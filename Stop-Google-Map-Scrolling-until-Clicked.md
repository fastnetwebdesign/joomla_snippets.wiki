    <div class="overlay map" onClick="style.pointerEvents='none'"></div>
    <div id="map" class="map-wrapper"></div>

    <style>
    // add overlay on top of google map to stop zooming when scrolling page
    .overlay.map {
	 background:transparent;
	 position:relative;
	 width:100%;
	 height:300px; /* iframe/map height */
	 top:300px;  /* iframe/map height */
	 margin-top:-300px;  /* iframe/map height */
	 z-index: 2;``
    }
    </style>