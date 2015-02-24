1. OnUpdate: If there is no changed chunk remeshing being done -> Move all the changes from queue1 into queue2 (actually store them in chunks) Mark those as having unapplied changes.
2. OnUpdate: For each chunk that has no readers and writers -> apply chunk changes. Remove pending changes flag. Move that chunk and all affected chunks into dirty queue. Filter out ones that are already in dirty queue.
3. OnUpdate: For each dirty chunk which has all adjacent chunks with applied changes -> if chunk has no readers and writers send to remesh. When chunk is done move to queue of remeshed chunks.
4. When all chunks from all queues are in the last queue swap their meshes.
5. Clear queue

General chunk update process:

1. chunkMan.updateObserverPosition<br>
  Can add chunks to remove queue if they are out of bounds of client view distance.
1. Connection update<br>
  Here new chunk data and chunk updates can be received. Those are processed in onChunkLoaded and onChunkChanged methods of chunkMan which calls same methods in ChunkMeshMan. onChunkLoaded on already loaded chunk is threated as full chunk update.
1. **chunkMan**.update
  1. **chunkMeshMan**.update
    1. receive mesh results from mesh workers.
       Calls `onMeshLoaded` with received data. If chunk.`isDirty` then mesh is added to **chunk**'s `newMeshData` variable and `isDirty` flag is unset. `numDirtyChunksPending` is decremented.

    1. startMeshUpdateCycle<br>
      Checks if there is any chunks that have changes.
      Starts new mesh update cycle if previous one was completed and there are changes.
      Adds changed chunks to `changedChunks` queue on new cycle start.

    1. applyChunkChanges<br>
      Applies changes to chunks
      Calculates affected chunks and adds them to `chunksToMesh` queue

    1. meshChunks<br>
      Only chunks which neighbours has no unapplied changes can be meshed.
      Sends chunks from `chunksToMesh` queue to mesh worker and moves them to `dirtyChunks` queue. Increments `numDirtyChunksPending` by 1 for each chunk sent to be meshed.

    1. processDirtyChunks<br>
      When all queues except `dirtyChunks` are empty and `numDirtyChunksPending == 0` it swaps all the meshes.

1. chunkMan.processRemoveQueue<br>
  removes all chunks that are in removeQueue and are not used anymore.