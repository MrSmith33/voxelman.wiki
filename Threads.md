There are following threads:
* main thread. Manages input, graphics, update. Controles other threads.
* chunk generation workers. They take commands sent by main thread, generate chunk and send it back.
* mesh generation workers. They take commands sent by main thread, generate chunk mesh and send it back.
* chunk storage thread. It takes requests from main thread (load chunk, save chunk) and loads/saves chunk from/to disk, or, when loading, if there is no chunk on disk, sends command to chunk generation worker.

main -> chunk storage -> generation -> mesh -> main
