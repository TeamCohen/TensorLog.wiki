
==== Saving What Was Learned ====

TensorLog's interactions with the data are a little complicated.  If you've created a compiler object <code>tlog</code>, then <code>tlog.db</code> is one version of the database, defined as a bunch of sparse matrices.  You can load these in serialized form, or write them back out.  Some of these database relations are marked as parameters, so Tensorflow will update them; however, for various reasons, Tensorflow's updates are done on local copies of these relations, not the relations themselves.  So if you want to save something you've learned, the proper incantations are:

  tlog.set_all_db_params_to_learned_values(session)  # save the copies learned by tf into tlog.db
  tlog.serialize_db(directory_name) # save the tensorlog database to a set of files in directory_name  

Here <code>directory_name</code> is a string which names a file (that will be opened with Python's <code>open</code> routine. If it's necessary to save things to a stream instead, it's a little more complicated. Instead of a directory, you need to set up two streams, one to hold schema information, and one to hold the actual data.  (The schema stream <code>schema_fp<code> will be accessed by the method <code>schema_fp.write(line_of_text)</code> and the data stream will be passed along to <code>scipy.io.savemat</code>.) You can open the streams and incant

  tlog.db.serializeDataTo(data_stream)
  tlog.db.schema.serializeTo(schema_stream)

The <code>tlog.db.serializeDataTo/code> takes a keyword argument: <code>filter="fixed"</code> will save just non-trainable relations, and <code>filter="params"</code> just the trainable ones.  The default is to save everything.

==== Typed relations ====

==== Minibatches ====

==== Multi-output learning ====

==== Using Tensorlog  inference functions inside a Tensorflow expression ====

===== Using Tensorflow expressions inside a Tensorlog inference function ====