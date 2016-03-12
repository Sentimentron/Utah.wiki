Used the `db.t2.small` database type.

## Total IOPs

With 3 `test_write.py` and 1 `test_append_speed.py` scripts running, database server maxed out at 800 IOP/s (about 8 MB/s), which meets the 95% baseline database throughput estimated by the model with room for keywords.

## Keywords/second
Per thread, we got an insert rate of 350-500 keywords per second which almost meets the 95% level.

## Append tests
Between 30-35K values per second. 

<pre>

ime to insert 10000 entries was 0.0283 seconds (353005.3780 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0328 seconds (305020.3259 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0277 seconds (360713.4626 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0315 seconds (317788.8229 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0284 seconds (352515.8427 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0335 seconds (298692.7974 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0299 seconds (334236.7857 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0306 seconds (327291.3415 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0276 seconds (362465.3462 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0324 seconds (308470.4827 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0334 seconds (299612.4037 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0324 seconds (308345.7574 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0323 seconds (309163.9762 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0303 seconds (330267.9591 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0307 seconds (325409.7585 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0275 seconds (363451.5866 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0313 seconds (319488.1248 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0293 seconds (340726.0823 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0378 seconds (264203.1332 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0302 seconds (331081.3435 values per         second, 3.53 % done
Time to insert 10000 entries was 0.0297 seconds (336835.0720 values per         second, 3.53 % done
</pre>