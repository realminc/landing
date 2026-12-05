# Video asset provenance

`nasa-apollo11-descent-ascii-source.mp4` is the active silent 13.33-second
excerpt from NASA's Apollo 11 historical b-roll. The first 30 frames of the
original selection were removed so the asset begins directly on the diagonal
onboard descent/contact view, without the preceding Mission Control shot. It is
640 pixels wide, 18 fps, and encoded without audio for client-side ASCII
sampling.

`nasa-apollo11-moonwalk-ascii-source.mp4` preserves the previous 10-second
moonwalk candidate for immediate rollback. It begins at 00:01:30 in NASA's
`Apollo_11_moonwalk_montage_720p` asset and is encoded at 640 × 360 and 18 fps.

- Active NASA record: https://images.nasa.gov/details/KSC-19690716-MH-NAS01-0001-Apollo_11_Historical_Footage_and_Broll-DVC_1560
- Active NASA asset collection: https://images-assets.nasa.gov/video/KSC-19690716-MH-NAS01-0001-Apollo_11_Historical_Footage_and_Broll-DVC_1560/collection.json
- Rollback NASA record: https://images.nasa.gov/details/Apollo_11_moonwalk_montage_720p

The landing page does not display the video directly. A canvas samples each
frame at glyph-grid resolution and renders the result as text characters.
