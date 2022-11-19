# Create new Unit Test Pproject
## Prerequisites
* Create an new Test Folder
* Add a NUnit Test Source File
## Edit prebuild.xml
If the parent Project does not exclude Tests be sure to exclude them in the prebuild.xml

```
      <Files>
         <Match pattern="*.cs" recurse="true">
         <Exclude name="obj" pattern="obj"/>
         <Exclude name="Tests" pattern="Tests"/>
      </Match>
```

An Example Test Project

```
    <Project name="OpenSim.Server.Base.Tests" path="OpenSim/Server/Base/Tests" type="Library">
      <Configuration name="Debug">
        <Options>
          <OutputPath>../../../../bin/</OutputPath>
        </Options>
      </Configuration>
      <Configuration name="Release">
        <Options>
          <OutputPath>../../../../bin/</OutputPath>
        </Options>
      </Configuration>

      <ReferencePath>../../../../bin/</ReferencePath>
      <Reference name="System"/>
      <Reference name="OpenSim.Data"/>
      <Reference name="OpenSim.Services.Interfaces"/>
      <Reference name="OpenSim.Tests.Common"/>
      <Reference name="OpenSim.Server.Base"/>
      <Reference name="log4net" path="../../../../bin/"/>
      <Reference name="nunit.framework" path="../../../../bin/"/>

      <Files>
        <Match pattern="*.cs" recurse="true">
          <Exclude name="obj" pattern="obj"/>
        </Match>
      </Files>
    </Project>
```
