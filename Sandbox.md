<table><tr><td>
<pre lang="javascript">
var Queue = require('bee-queue');
var queue = new Queue('example');

var job = queue.createJob({x: 2});
job.on('succeeded', function (result) {
  console.log(job.id + ': ' + result);
});
job.save();
</pre>
</td></tr><tr><td>
<pre lang="javascript">
var Queue = require('bee-queue');
var queue = new Queue('example');

queue.process(function (job, done) {
  done(null, job.data.x * 3);
});
</pre>
</td></tr></table>