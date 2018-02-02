#Remove accents from string
#using unidecode

from pyspark.sql.types import *
import unidecode

#udf
sqlContext.registerFunction("udfformatStr", lambda x: unidecode.unidecode(unicode(x)), StringType())

#method

def formatStr(str):
    str_clean =  unidecode.unidecode(unicode(str))
    return str_clean