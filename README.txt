Buffalo Field Photo Map - self-hosted copy
==========================================

What this is
  The same page as the Buffalo field photo map in Claude, for your own
  web host. Base maps: Topo (Copernicus 30 m elevation: relief shading
  and contours, 10 m apart when zoomed in) and a plain map. No API key is needed.
  Photo notes and the field issues dashboard only work in the shared
  Claude version (they are stored there); this copy shows the map only.

Setup
  Upload this whole folder (index.html, layers.json, photos.json,
  sync.json, thumbs/, topo/) to any web host: company website,
  SharePoint site, an internal server, etc. It must be served over
  http(s); opening index.html straight from disk will not work.

What does not update by itself
  Photos and project layers are a snapshot. The sync rebuilds this zip
  every 12 hours (06:00 and 18:00); upload the changed files (usually photos.json,
  layers.json and new photos in thumbs/) for your copy to update. The map
  in Claude reads Chameleon live.
