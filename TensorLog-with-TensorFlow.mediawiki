If you're used to writing learners in Tensorflow you probably want to use Tensorlog's ability to compile logic into Tensorflow operations.  Here's an example of how to do that.

=== Using tensorlog.simple ===

Most of what you need for use Tensorlog within Tensorflow is encapsulated in the <code>simple</code> subpackage.  So start out by importing

  import tensorflow as tf
  from tensorlog import simple

Now you will want to load in your database and your rule set.