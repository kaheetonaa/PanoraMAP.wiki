    <View>
      <Image name="image" value="$ocr"/>
      <KeyPointLabels name="label" toName="image" strokeWidth="10" opacity=".5">
      <Label value="Openstreetmap" background="#00ff04"/><Label value="Non-Openstreetmap" background="#ff3700"/></KeyPointLabels>
      <TextArea name="osm-code" toName="image" editable="true" perRegion="true" required="true" rows="5" displayMode="region-list" strokeWidth="1"/>
    </View>