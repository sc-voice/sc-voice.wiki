### Sutta Web Page (v0.2.6)
The SC-Voice URL path for a sutta web page specifies the sutta id and settings. The path has the following format:
```
/scv/#/?iVoice=0&showId=false&scid=mn1
```
In the above, we have:

 | URL parameter | Description | Values |
 | :---- | :---- | :---- |
 | **iVoice** | The voice index | 0, 1 |
 | **showId** | Show SuttaCentral ID option | false, true |
 | **search** | SuttaCentral reference for a specific sutta | E.g., `mn1/en/sujato` |
 | **scid** | SuttaCentral ID of a sutta (DEPRECATED) | mn1, an2.1-10, ... |

Settings are optional, so the following are valid:
```
/scv/#/?scid=mn1
/scv/#/?scid=an2.1-10
```