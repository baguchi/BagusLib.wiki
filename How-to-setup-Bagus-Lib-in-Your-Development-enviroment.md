To add Bagus Lib to your development workspace, add the following to your build.gradle:



    repositories {
        maven {
            url = "https://api.modrinth.com/maven"
        }
    }



Below, add **in** dependencies



    implementation "maven.modrinth:bagus-lib:MC_VERSION-VERSION_NUMBER"



After that your build.gradle is like this




    ...
    
    repositories {
        maven {
            url = "https://api.modrinth.com/maven"
        }
    }    

    dependencies {
        implementation "net.neoforged:neoforge:NEOFORGE_VERSION"
        implementation "maven.modrinth:bagus-lib:MC_VERSION-VERSION_NUMBER"
    }
    ...



