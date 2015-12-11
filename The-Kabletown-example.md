Blah.

for i in `cat /tmp/12` ; do  f=`echo ${i} | sed -r 's/(^|_)([a-z])/\U\2/g'`  ; curl http://localhost:8080/api/${i}\?format=moosefixture\&join=no > ${f}.pm; echo ${f}; done 
