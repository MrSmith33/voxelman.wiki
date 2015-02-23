1. OnUpdate: If there is no changed chunk remeshing being done -> Move all the changes from queue1 into queue2 (actually store them in chunks) Mark those as having unapplied changes.
2. OnUpdate: For each chunk that has no readers and writers -> apply chunk changes. Remove pending changes flag. Move that chunk and all affected chunks into dirty queue. Filter out ones that are already in dirty queue.
3. OnUpdate: For each dirty chunk which has all adjacent chunks with applied changes -> if chunk has no readers and writers send to remesh. When chunk is done move to queue of remeshed chunks.
4. When all chunks from all queues are in the last queue swap their meshes.
5. Clear queue