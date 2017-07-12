Dit template is gebouwd in het kader van een opdracht bij de gemeente Zaanstad. Het kan aan update-fixed-info.xsl toegevoegd worden. Het template kijkt of er een WMS url is en voegt daar dan een WFS url aan toe. Kan ingezet worden voor gevallen dat de kaartserver zowel wms als wfs ondersteund op dezelfde url of door wms voor wfs te vervangen. Let op, dat deze omzetting niet opgaat voor coverage layers, die ipv wfs asl wcs ontsloten worden. Dit template houdt daar geen rekening mee.


    <xsl:template match="gmd:transferOptions">
        <xsl:copy>
            <xsl:copy-of select="@*" />
                 <xsl:for-each select="gmd:MD_DigitalTransferOptions">
				<xsl:copy>
					<xsl:copy-of select="@*" />

                  
					<xsl:apply-templates select="gmd:onLine[normalize-space(gmd:CI_OnlineResource/gmd:protocol/gco:CharacterString) != 'application/vnd.ogc.wms_xml']" />

			
					<xsl:for-each select="gmd:onLine[normalize-space(gmd:CI_OnlineResource/gmd:protocol/gco:CharacterString) = 'application/vnd.ogc.wms_xml']">
						<xsl:copy>
							<xsl:copy-of select="@*" />

							<xsl:for-each select="gmd:CI_OnlineResource">
								<xsl:copy>
									<xsl:copy-of select="@*" />

									<xsl:apply-templates select="gmd:linkage" />

									<gmd:protocol>
										<gco:CharacterString>OGC:WMS</gco:CharacterString>
									</gmd:protocol>

									<xsl:apply-templates select="gmd:applicationProfile" />
									<xsl:apply-templates select="gmd:name" />
									<xsl:apply-templates select="gmd:description" />
									<xsl:apply-templates select="gmd:function" />
								</xsl:copy>
							</xsl:for-each>
						</xsl:copy>
					</xsl:for-each>

					
					<xsl:for-each select="gmd:onLine[normalize-space(gmd:CI_OnlineResource/gmd:protocol/gco:CharacterString) = 'application/vnd.ogc.wms_xml' or
                                                     normalize-space(gmd:CI_OnlineResource/gmd:protocol/gco:CharacterString) = 'OGC:WMS']">
						<xsl:variable name="layerName" select="normalize-space(gmd:CI_OnlineResource/gmd:name/gco:CharacterString)"/>
						<xsl:variable name="wmsUrl" select="normalize-space(gmd:CI_OnlineResource/gmd:linkage/gmd:URL)"/>

						<xsl:variable name="qm"><xsl:if test="not(contains($wmsUrl,'?'))">?</xsl:if></xsl:variable>
						<xsl:variable name="wfsUrl" select="concat(replace(replace($wmsUrl, 'wms', 'wfs'), 'WMS', 'WFS'),$qm)"/>

						<xsl:variable name="wfsCsvUrl" select="concat($wfsUrl, '&amp;version=1.0.0&amp;request=GetFeature&amp;typeName=', $layerName, '&amp;outputFormat=csv')"/>
						<xsl:variable name="wfsShapeUrl" select="concat($wfsUrl, '&amp;version=1.0.0&amp;request=GetFeature&amp;typeName=', $layerName, '&amp;outputFormat=shape-zip')"/>

						<xsl:if test="count(//gmd:onLine[normalize-space(gmd:CI_OnlineResource/gmd:protocol/gco:CharacterString) = 'OGC:WFS' and
                            normalize-space(gmd:CI_OnlineResource/gmd:linkage/gmd:URL) = $wfsUrl]) = 0">
							<gmd:onLine>
								<gmd:CI_OnlineResource>
									<gmd:linkage>
										<gmd:URL><xsl:value-of select="$wfsUrl"/></gmd:URL>
									</gmd:linkage>
									<gmd:protocol>
										<gco:CharacterString>OGC:WFS</gco:CharacterString>
									</gmd:protocol>
									<gmd:name><gco:CharacterString><xsl:value-of select="$layerName"/></gco:CharacterString></gmd:name>
									<gmd:description gco:nilReason="missing">
										<gco:CharacterString/>
									</gmd:description>
								</gmd:CI_OnlineResource>
							</gmd:onLine>
						</xsl:if>

						<xsl:if test="count(//gmd:onLine[normalize-space(gmd:CI_OnlineResource/gmd:protocol/gco:CharacterString) = 'download' and
							normalize-space(gmd:CI_OnlineResource/gmd:linkage/gmd:URL) = $wfsCsvUrl]) = 0">
							<gmd:onLine>
								<gmd:CI_OnlineResource>
									<gmd:linkage>
										<gmd:URL><xsl:value-of select="$wfsCsvUrl"/></gmd:URL>
									</gmd:linkage>
									<gmd:protocol>
										<gco:CharacterString>download</gco:CharacterString>
									</gmd:protocol>
									<gmd:name>
										<gmx:MimeFileType type="text/csv">CSV</gmx:MimeFileType>
									</gmd:name>
									<gmd:description gco:nilReason="missing">
										<gco:CharacterString/>
									</gmd:description>
								</gmd:CI_OnlineResource>
							</gmd:onLine>
						</xsl:if>

						<xsl:if test="count(//gmd:onLine[normalize-space(gmd:CI_OnlineResource/gmd:protocol/gco:CharacterString) = 'download' and
							normalize-space(gmd:CI_OnlineResource/gmd:linkage/gmd:URL) = $wfsShapeUrl]) = 0">
							<gmd:onLine>
								<gmd:CI_OnlineResource>
									<gmd:linkage>
										<gmd:URL><xsl:value-of select="concat($wfsUrl, '&amp;version=1.0.0&amp;request=GetFeature&amp;typeName=', $layerName, '&amp;outputFormat=shape-zip')"/></gmd:URL>
									</gmd:linkage>
									<gmd:protocol>
										<gco:CharacterString>download</gco:CharacterString>
									</gmd:protocol>
									<gmd:name>
										<gmx:MimeFileType type="application/zip">Shape-zip</gmx:MimeFileType>
									</gmd:name>
									<gmd:description gco:nilReason="missing">
										<gco:CharacterString/>
									</gmd:description>
								</gmd:CI_OnlineResource>
							</gmd:onLine>
						</xsl:if>
					</xsl:for-each>

				</xsl:copy>
			</xsl:for-each>
		</xsl:copy>
	</xsl:template>`
