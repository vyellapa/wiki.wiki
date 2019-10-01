Welcome to the wiki wiki!

xvfb-run -d /opt/common/CentOS_7/java/jdk1.8.0_202/bin/java -Xmx4000m -Dapple.laf.useScreenMenuBar=true -Djava.net.preferIPv4Stack=true -jar /ifs/work/leukgen/opt/igv/batch_runner_patch/igv.jar -g /ifs/work/leukgen/ref/homo_sapiens/GRCh37d5/igv/gr37offline.genome -b /ifs/res/leukgen/local/opt/leukdc/frontend/220/RESULTS/misc_juno/igv/I-H-130718-T1-12-D1-1/igvbatch_0.txt -h 2550 -w 2550

less /ifs/res/leukgen/local/opt/leukdc/frontend/220/RESULTS/misc_juno/igv/I-H-130718-T1-12-D1-1/igvbatch_0.txt|head
new
load /work/isabl/data/analyses/29/15/162915/I-H-130718-T1-12-D1-1.bam
goto chr1:16834294-16834894 chr1:16836035-16836635
sort base
expand
maxPanelHeight 6250
snapshotDirectory /ifs/res/leukgen/local/opt/leukdc/frontend/220/RESULTS/misc_juno/igv/I-H-130718-T1-12-D1-1
snapshot I-H-130718-T1-12-D1-1_1_16834594_1_16836335.png
new
load /work/isabl/data/analyses/29/15/162915/I-H-130718-T1-12-D1-1.bam