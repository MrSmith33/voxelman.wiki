There are following threads:
* main thread. Manages input, graphics, updates. Controls mesh and chunk storage threads.
* chunk generation workers. They take commands sent by chunk storage thread, generate chunk and send it to main thread.
* mesh generation workers. They take commands sent by main thread, generate chunk mesh and send it back.
* chunk storage thread. It takes requests from main thread (load chunk, save chunk) and loads/saves chunk from/to disk, or, when there is no chunk on disk, sends command to chunk generation worker.

![threads](https://cloud.githubusercontent.com/assets/1129910/5516450/2e2465be-88a7-11e4-9236-24cd3a1b450f.png)