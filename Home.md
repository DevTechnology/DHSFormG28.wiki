Welcome to the DHSFormG28 wiki!

# Notes

## Jenkins

12/22/2017 - Ran into an issue today where I stopped a Jenkins pipeline job before it completed, which made it turn into a zombie I could not kill.  The only way to kill it was to go to Manage Jenkins->Script Console and type the following:

<pre>
Jenkins.instance.getItemByFullName("DHSFormG28-API").getBuildByNumber(15).finish(hudson.model.Result.ABORTED, new java.io.IOException("Aborting build"));
</pre>

The zombie could survive a Jenkins restart!
