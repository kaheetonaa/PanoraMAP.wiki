    <View>
      <KeyPointLabels name="label" toName="image" strokeWidth="10" opacity=".5">
      <Label value="OSM" background="#00ff04"/><Label value="Non-OSM" background="#ff3700"/></KeyPointLabels>
      <Image name="image" value="$ocr"/>
      <TextArea name="osm-code" toName="image" editable="true" perRegion="true" required="true" rows="5" strokeWidth="1"/>
    </View>