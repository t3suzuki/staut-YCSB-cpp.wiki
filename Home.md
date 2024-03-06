Welcome to the staut-YCSB-cpp wiki!

<pre>
git clone git@github.com:t3suzuki/staut-YCSB-cpp.git
git clone argobots
git clone mylib
git clone rocksdb (with patch)
git clone wiredtiger (with patch)

# change nvme id (/dev/nvmeX) and PCIe bus addr in makefile.env and ycsb-cpp.py
make -f makefile.env init

# set mode/op/dbengine in ycsb-cpp.py
# mode = native/io_uring/abt
# op = set/get
# dbengine = rocksdb/wiredtiger
python ycsb-cpp.py

# enable USE_BACKUP in ycsb-cpp.py
# set op generates backup dir. It requires staut/abt_backup/abt_backup commands for abt.
# get copies backup dir to rundir and execute it.
backup data in mountpoint2/tomoya-s/ycsb-...
rundir in mountpoint/tomoya-s/ycsb-...
</pre>

