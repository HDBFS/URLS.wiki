Test Code..
---------------------------------------------------------------------------
<appSettings>
    <add key="aspnet:MaxJsonDeserializerMembers" value="150000" />
</appSettings>
----------------------------------------------------------------------------------------
You may need to bump the generic maximum request length (in kilobytes, example is 1GB)

<configuration>
  <system.web>
    <httpRuntime maxRequestLength="1048576" />
  </system.web>
</configuration>
-----------------------------------------------------------------------------------------
And if you're using IIS 7, probably bump max content length (in bytes, example is 1GB)

<system.webServer>
  <security>
    <requestFiltering>
      <requestLimits maxAllowedContentLength="1073741824" />
    </requestFiltering>
  </security>
</system.webServer>
-------------------------------------------------------------------------
<appSettings>
    <add key="aspnet:MaxJsonDeserializerMembers" value="2147483644" />
</appSettings>
<appSettings>
    <add key="aspnet:MaxJsonDeserializerMembers" value="150000" />
</appSettings>