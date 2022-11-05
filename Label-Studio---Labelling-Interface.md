    <View style="display: flex;">
     <View style="flex: 75%">
      <KeyPointLabels name="label" toName="image" strokeWidth="10" opacity=".5">
      <Label value="OSM" background="#00ff04"/><Label value="Non-OSM" background="#ff3700"/></KeyPointLabels>
      <Image name="image" value="$ocr"/>
    </View>
      <View style="flex: 25%; margin-left: 1em">
        <TextArea name="osm-code" toName="image" editable="true" perRegion="true" required="true" rows="5" strokeWidth="1" placeholder="OSMid/Non-OSM-position"/>
      </View>
    </View>