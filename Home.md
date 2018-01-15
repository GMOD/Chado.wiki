### acquisition 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
acquisition_id | bigint | nextval('chado.acquisition_acquisition_id_seq'::regclass) | NO 
assay_id | bigint | None | NO 
protocol_id | bigint | None | YES 
channel_id | bigint | None | YES 
acquisitiondate | timestamp without time zone | now() | YES 
name | text | None | YES 
uri | text | None | YES 

### acquisition_relationship 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
acquisition_relationship_id | bigint | nextval('chado.acquisition_relationship_acquisition_relationship_id_seq'::regclass) | NO 
subject_id | bigint | None | NO 
type_id | bigint | None | NO 
object_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### acquisitionprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
acquisitionprop_id | bigint | nextval('chado.acquisitionprop_acquisitionprop_id_seq'::regclass) | NO 
acquisition_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### all_feature_names 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_id | bigint | None | YES 
name | character varying | None | YES 
organism_id | bigint | None | YES 

### analysis 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
analysis_id | bigint | nextval('chado.analysis_analysis_id_seq'::regclass) | NO 
name | character varying | None | YES 
description | text | None | YES 
program | character varying | None | NO 
programversion | character varying | None | NO 
algorithm | character varying | None | YES 
sourcename | character varying | None | YES 
sourceversion | character varying | None | YES 
sourceuri | text | None | YES 
timeexecuted | timestamp without time zone | now() | NO 

### analysis_cvterm 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
analysis_cvterm_id | bigint | nextval('chado.analysis_cvterm_analysis_cvterm_id_seq'::regclass) | NO 
analysis_id | bigint | None | NO 
cvterm_id | bigint | None | NO 
is_not | boolean | false | NO 
rank | integer | 0 | NO 

### analysis_dbxref 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
analysis_dbxref_id | bigint | nextval('chado.analysis_dbxref_analysis_dbxref_id_seq'::regclass) | NO 
analysis_id | bigint | None | NO 
dbxref_id | bigint | None | NO 
is_current | boolean | true | NO 

### analysis_organism 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
analysis_id | bigint | None | NO 
organism_id | bigint | None | NO 

### analysis_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
analysis_pub_id | bigint | nextval('chado.analysis_pub_analysis_pub_id_seq'::regclass) | NO 
analysis_id | bigint | None | NO 
pub_id | bigint | None | NO 

### analysis_relationship 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
analysis_relationship_id | bigint | nextval('chado.analysis_relationship_analysis_relationship_id_seq'::regclass) | NO 
subject_id | bigint | None | NO 
object_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### analysisfeature 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
analysisfeature_id | bigint | nextval('chado.analysisfeature_analysisfeature_id_seq'::regclass) | NO 
feature_id | bigint | None | NO 
analysis_id | bigint | None | NO 
rawscore | double precision | None | YES 
normscore | double precision | None | YES 
significance | double precision | None | YES 
identity | double precision | None | YES 

### analysisfeatureprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
analysisfeatureprop_id | bigint | nextval('chado.analysisfeatureprop_analysisfeatureprop_id_seq'::regclass) | NO 
analysisfeature_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | None | NO 

### analysisprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
analysisprop_id | bigint | nextval('chado.analysisprop_analysisprop_id_seq'::regclass) | NO 
analysis_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### arraydesign 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
arraydesign_id | bigint | nextval('chado.arraydesign_arraydesign_id_seq'::regclass) | NO 
manufacturer_id | bigint | None | NO 
platformtype_id | bigint | None | NO 
substratetype_id | bigint | None | YES 
protocol_id | bigint | None | YES 
dbxref_id | bigint | None | YES 
name | text | None | NO 
version | text | None | YES 
description | text | None | YES 
array_dimensions | text | None | YES 
element_dimensions | text | None | YES 
num_of_elements | integer | None | YES 
num_array_columns | integer | None | YES 
num_array_rows | integer | None | YES 
num_grid_columns | integer | None | YES 
num_grid_rows | integer | None | YES 
num_sub_columns | integer | None | YES 
num_sub_rows | integer | None | YES 

### arraydesignprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
arraydesignprop_id | bigint | nextval('chado.arraydesignprop_arraydesignprop_id_seq'::regclass) | NO 
arraydesign_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### assay 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
assay_id | bigint | nextval('chado.assay_assay_id_seq'::regclass) | NO 
arraydesign_id | bigint | None | NO 
protocol_id | bigint | None | YES 
assaydate | timestamp without time zone | now() | YES 
arrayidentifier | text | None | YES 
arraybatchidentifier | text | None | YES 
operator_id | bigint | None | NO 
dbxref_id | bigint | None | YES 
name | text | None | YES 
description | text | None | YES 

### assay_biomaterial 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
assay_biomaterial_id | bigint | nextval('chado.assay_biomaterial_assay_biomaterial_id_seq'::regclass) | NO 
assay_id | bigint | None | NO 
biomaterial_id | bigint | None | NO 
channel_id | bigint | None | YES 
rank | integer | 0 | NO 

### assay_project 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
assay_project_id | bigint | nextval('chado.assay_project_assay_project_id_seq'::regclass) | NO 
assay_id | bigint | None | NO 
project_id | bigint | None | NO 

### assayprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
assayprop_id | bigint | nextval('chado.assayprop_assayprop_id_seq'::regclass) | NO 
assay_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### biomaterial 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
biomaterial_id | bigint | nextval('chado.biomaterial_biomaterial_id_seq'::regclass) | NO 
taxon_id | bigint | None | YES 
biosourceprovider_id | bigint | None | YES 
dbxref_id | bigint | None | YES 
name | text | None | YES 
description | text | None | YES 

### biomaterial_dbxref 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
biomaterial_dbxref_id | bigint | nextval('chado.biomaterial_dbxref_biomaterial_dbxref_id_seq'::regclass) | NO 
biomaterial_id | bigint | None | NO 
dbxref_id | bigint | None | NO 

### biomaterial_relationship 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
biomaterial_relationship_id | bigint | nextval('chado.biomaterial_relationship_biomaterial_relationship_id_seq'::regclass) | NO 
subject_id | bigint | None | NO 
type_id | bigint | None | NO 
object_id | bigint | None | NO 

### biomaterial_treatment 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
biomaterial_treatment_id | bigint | nextval('chado.biomaterial_treatment_biomaterial_treatment_id_seq'::regclass) | NO 
biomaterial_id | bigint | None | NO 
treatment_id | bigint | None | NO 
unittype_id | bigint | None | YES 
value | real | None | YES 
rank | integer | 0 | NO 

### biomaterialprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
biomaterialprop_id | bigint | nextval('chado.biomaterialprop_biomaterialprop_id_seq'::regclass) | NO 
biomaterial_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### blast_hit_data 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
analysisfeature_id | integer | None | NO 
analysis_id | integer | None | NO 
feature_id | integer | None | NO 
db_id | integer | None | NO 
hit_num | integer | None | NO 
hit_name | character varying | None | YES 
hit_url | text | None | YES 
hit_description | text | None | YES 
hit_organism | character varying | None | YES 
blast_org_id | integer | None | YES 
hit_accession | character varying | None | YES 
hit_best_eval | double precision | None | YES 
hit_best_score | double precision | None | YES 
hit_pid | double precision | None | YES 

### blast_organisms 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
blast_org_id | integer | nextval('chado.blast_organisms_blast_org_id_seq'::regclass) | NO 
blast_org_name | character varying | None | YES 

### cell_line 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cell_line_id | bigint | nextval('chado.cell_line_cell_line_id_seq'::regclass) | NO 
name | character varying | None | YES 
uniquename | character varying | None | NO 
organism_id | bigint | None | NO 
timeaccessioned | timestamp without time zone | now() | NO 
timelastmodified | timestamp without time zone | now() | NO 

### cell_line_cvterm 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cell_line_cvterm_id | bigint | nextval('chado.cell_line_cvterm_cell_line_cvterm_id_seq'::regclass) | NO 
cell_line_id | bigint | None | NO 
cvterm_id | bigint | None | NO 
pub_id | bigint | None | NO 
rank | integer | 0 | NO 

### cell_line_cvtermprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cell_line_cvtermprop_id | bigint | nextval('chado.cell_line_cvtermprop_cell_line_cvtermprop_id_seq'::regclass) | NO 
cell_line_cvterm_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### cell_line_dbxref 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cell_line_dbxref_id | bigint | nextval('chado.cell_line_dbxref_cell_line_dbxref_id_seq'::regclass) | NO 
cell_line_id | bigint | None | NO 
dbxref_id | bigint | None | NO 
is_current | boolean | true | NO 

### cell_line_feature 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cell_line_feature_id | bigint | nextval('chado.cell_line_feature_cell_line_feature_id_seq'::regclass) | NO 
cell_line_id | bigint | None | NO 
feature_id | bigint | None | NO 
pub_id | bigint | None | NO 

### cell_line_library 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cell_line_library_id | bigint | nextval('chado.cell_line_library_cell_line_library_id_seq'::regclass) | NO 
cell_line_id | bigint | None | NO 
library_id | bigint | None | NO 
pub_id | bigint | None | NO 

### cell_line_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cell_line_pub_id | bigint | nextval('chado.cell_line_pub_cell_line_pub_id_seq'::regclass) | NO 
cell_line_id | bigint | None | NO 
pub_id | bigint | None | NO 

### cell_line_relationship 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cell_line_relationship_id | bigint | nextval('chado.cell_line_relationship_cell_line_relationship_id_seq'::regclass) | NO 
subject_id | bigint | None | NO 
object_id | bigint | None | NO 
type_id | bigint | None | NO 

### cell_line_synonym 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cell_line_synonym_id | bigint | nextval('chado.cell_line_synonym_cell_line_synonym_id_seq'::regclass) | NO 
cell_line_id | bigint | None | NO 
synonym_id | bigint | None | NO 
pub_id | bigint | None | NO 
is_current | boolean | false | NO 
is_internal | boolean | false | NO 

### cell_lineprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cell_lineprop_id | bigint | nextval('chado.cell_lineprop_cell_lineprop_id_seq'::regclass) | NO 
cell_line_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### cell_lineprop_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cell_lineprop_pub_id | bigint | nextval('chado.cell_lineprop_pub_cell_lineprop_pub_id_seq'::regclass) | NO 
cell_lineprop_id | bigint | None | NO 
pub_id | bigint | None | NO 

### chadoprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
chadoprop_id | bigint | nextval('chado.chadoprop_chadoprop_id_seq'::regclass) | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### channel 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
channel_id | bigint | nextval('chado.channel_channel_id_seq'::regclass) | NO 
name | text | None | NO 
definition | text | None | NO 

### common_ancestor_cvterm 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cvterm1_id | bigint | None | YES 
cvterm2_id | bigint | None | YES 
ancestor_cvterm_id | bigint | None | YES 
pathdistance1 | integer | None | YES 
pathdistance2 | integer | None | YES 
total_pathdistance | integer | None | YES 

### common_descendant_cvterm 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cvterm1_id | bigint | None | YES 
cvterm2_id | bigint | None | YES 
ancestor_cvterm_id | bigint | None | YES 
pathdistance1 | integer | None | YES 
pathdistance2 | integer | None | YES 
total_pathdistance | integer | None | YES 

### contact 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
contact_id | bigint | nextval('chado.contact_contact_id_seq'::regclass) | NO 
type_id | bigint | None | YES 
name | character varying | None | NO 
description | character varying | None | YES 

### contact_relationship 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
contact_relationship_id | bigint | nextval('chado.contact_relationship_contact_relationship_id_seq'::regclass) | NO 
type_id | bigint | None | NO 
subject_id | bigint | None | NO 
object_id | bigint | None | NO 

### contactprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
contactprop_id | bigint | nextval('chado.contactprop_contactprop_id_seq'::regclass) | NO 
contact_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### control 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
control_id | bigint | nextval('chado.control_control_id_seq'::regclass) | NO 
type_id | bigint | None | NO 
assay_id | bigint | None | NO 
tableinfo_id | bigint | None | NO 
row_id | integer | None | NO 
name | text | None | YES 
value | text | None | YES 
rank | integer | 0 | NO 

### cv 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cv_id | bigint | nextval('chado.cv_cv_id_seq'::regclass) | NO 
name | character varying | None | NO 
definition | text | None | YES 

### cv_cvterm_count 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
name | character varying | None | YES 
num_terms_excl_obs | bigint | None | YES 

### cv_cvterm_count_with_obs 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
name | character varying | None | YES 
num_terms_incl_obs | bigint | None | YES 

### cv_leaf 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cv_id | bigint | None | YES 
cvterm_id | bigint | None | YES 

### cv_link_count 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cv_name | character varying | None | YES 
relation_name | character varying | None | YES 
relation_cv_name | character varying | None | YES 
num_links | bigint | None | YES 

### cv_path_count 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cv_name | character varying | None | YES 
relation_name | character varying | None | YES 
relation_cv_name | character varying | None | YES 
num_paths | bigint | None | YES 

### cv_root 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cv_id | bigint | None | YES 
root_cvterm_id | bigint | None | YES 

### cv_root_mview 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
name | character varying | None | NO 
cvterm_id | bigint | None | NO 
cv_id | bigint | None | NO 
cv_name | character varying | None | NO 

### cvprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cvprop_id | bigint | nextval('chado.cvprop_cvprop_id_seq'::regclass) | NO 
cv_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### cvterm 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cvterm_id | bigint | nextval('chado.cvterm_cvterm_id_seq'::regclass) | NO 
cv_id | bigint | None | NO 
name | character varying | None | NO 
definition | text | None | YES 
dbxref_id | bigint | None | NO 
is_obsolete | integer | 0 | NO 
is_relationshiptype | integer | 0 | NO 

### cvterm_dbxref 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cvterm_dbxref_id | bigint | nextval('chado.cvterm_dbxref_cvterm_dbxref_id_seq'::regclass) | NO 
cvterm_id | bigint | None | NO 
dbxref_id | bigint | None | NO 
is_for_definition | integer | 0 | NO 

### cvterm_relationship 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cvterm_relationship_id | bigint | nextval('chado.cvterm_relationship_cvterm_relationship_id_seq'::regclass) | NO 
type_id | bigint | None | NO 
subject_id | bigint | None | NO 
object_id | bigint | None | NO 

### cvtermpath 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cvtermpath_id | bigint | nextval('chado.cvtermpath_cvtermpath_id_seq'::regclass) | NO 
type_id | bigint | None | YES 
subject_id | bigint | None | NO 
object_id | bigint | None | NO 
cv_id | bigint | None | NO 
pathdistance | integer | None | YES 

### cvtermprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cvtermprop_id | bigint | nextval('chado.cvtermprop_cvtermprop_id_seq'::regclass) | NO 
cvterm_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | ''::text | NO 
rank | integer | 0 | NO 

### cvtermsynonym 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cvtermsynonym_id | bigint | nextval('chado.cvtermsynonym_cvtermsynonym_id_seq'::regclass) | NO 
cvterm_id | bigint | None | NO 
synonym | character varying | None | NO 
type_id | bigint | None | YES 

### db 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
db_id | bigint | nextval('chado.db_db_id_seq'::regclass) | NO 
name | character varying | None | NO 
description | character varying | None | YES 
urlprefix | character varying | None | YES 
url | character varying | None | YES 

### db_dbxref_count 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
name | character varying | None | YES 
num_dbxrefs | bigint | None | YES 

### dbprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
dbprop_id | bigint | nextval('chado.dbprop_dbprop_id_seq'::regclass) | NO 
db_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### dbxref 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
dbxref_id | bigint | nextval('chado.dbxref_dbxref_id_seq'::regclass) | NO 
db_id | bigint | None | NO 
accession | character varying | None | NO 
version | character varying | ''::character varying | NO 
description | text | None | YES 

### dbxrefprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
dbxrefprop_id | bigint | nextval('chado.dbxrefprop_dbxrefprop_id_seq'::regclass) | NO 
dbxref_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | ''::text | NO 
rank | integer | 0 | NO 

### dfeatureloc 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
featureloc_id | bigint | None | YES 
feature_id | bigint | None | YES 
srcfeature_id | bigint | None | YES 
nbeg | bigint | None | YES 
is_nbeg_partial | boolean | None | YES 
nend | bigint | None | YES 
is_nend_partial | boolean | None | YES 
strand | smallint | None | YES 
phase | integer | None | YES 
residue_info | text | None | YES 
locgroup | integer | None | YES 
rank | integer | None | YES 

### eimage 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
eimage_id | bigint | nextval('chado.eimage_eimage_id_seq'::regclass) | NO 
eimage_data | text | None | YES 
eimage_type | character varying | None | NO 
image_uri | character varying | None | YES 

### element 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
element_id | bigint | nextval('chado.element_element_id_seq'::regclass) | NO 
feature_id | bigint | None | YES 
arraydesign_id | bigint | None | NO 
type_id | bigint | None | YES 
dbxref_id | bigint | None | YES 

### element_relationship 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
element_relationship_id | bigint | nextval('chado.element_relationship_element_relationship_id_seq'::regclass) | NO 
subject_id | bigint | None | NO 
type_id | bigint | None | NO 
object_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### elementresult 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
elementresult_id | bigint | nextval('chado.elementresult_elementresult_id_seq'::regclass) | NO 
element_id | bigint | None | NO 
quantification_id | bigint | None | NO 
signal | double precision | None | NO 

### elementresult_relationship 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
elementresult_relationship_id | bigint | nextval('chado.elementresult_relationship_elementresult_relationship_id_seq'::regclass) | NO 
subject_id | bigint | None | NO 
type_id | bigint | None | NO 
object_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### environment 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
environment_id | bigint | nextval('chado.environment_environment_id_seq'::regclass) | NO 
uniquename | text | None | NO 
description | text | None | YES 

### environment_cvterm 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
environment_cvterm_id | bigint | nextval('chado.environment_cvterm_environment_cvterm_id_seq'::regclass) | NO 
environment_id | bigint | None | NO 
cvterm_id | bigint | None | NO 

### expression 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
expression_id | bigint | nextval('chado.expression_expression_id_seq'::regclass) | NO 
uniquename | text | None | NO 
md5checksum | character | None | YES 
description | text | None | YES 

### expression_cvterm 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
expression_cvterm_id | bigint | nextval('chado.expression_cvterm_expression_cvterm_id_seq'::regclass) | NO 
expression_id | bigint | None | NO 
cvterm_id | bigint | None | NO 
rank | integer | 0 | NO 
cvterm_type_id | bigint | None | NO 

### expression_cvtermprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
expression_cvtermprop_id | bigint | nextval('chado.expression_cvtermprop_expression_cvtermprop_id_seq'::regclass) | NO 
expression_cvterm_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### expression_feature 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_id | bigint | None | NO 
organism_id | bigint | None | NO 
feature_uniquename | character varying | None | NO 
organism_common_name | character varying | None | NO 
accession | character varying | None | YES 

### expression_feature_all 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_id | integer | None | NO 
feature_uniquename | character varying | None | NO 
biomaterial_id | integer | None | NO 
biomaterial_name | character varying | None | NO 
analysis_id | integer | None | NO 
analysis_name | character varying | None | NO 
signal | double precision | None | NO 

### expression_image 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
expression_image_id | bigint | nextval('chado.expression_image_expression_image_id_seq'::regclass) | NO 
expression_id | bigint | None | NO 
eimage_id | bigint | None | NO 

### expression_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
expression_pub_id | bigint | nextval('chado.expression_pub_expression_pub_id_seq'::regclass) | NO 
expression_id | bigint | None | NO 
pub_id | bigint | None | NO 

### expressionprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
expressionprop_id | bigint | nextval('chado.expressionprop_expressionprop_id_seq'::regclass) | NO 
expression_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### f_loc 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_id | bigint | None | YES 
name | character varying | None | YES 
dbxref_id | bigint | None | YES 
nbeg | bigint | None | YES 
nend | bigint | None | YES 
strand | smallint | None | YES 

### f_type 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_id | bigint | None | YES 
name | character varying | None | YES 
dbxref_id | bigint | None | YES 
type | character varying | None | YES 
residues | text | None | YES 
seqlen | bigint | None | YES 
md5checksum | character | None | YES 
type_id | bigint | None | YES 
timeaccessioned | timestamp without time zone | None | YES 
timelastmodified | timestamp without time zone | None | YES 

### feature 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_id | bigint | nextval('chado.feature_feature_id_seq'::regclass) | NO 
dbxref_id | bigint | None | YES 
organism_id | bigint | None | NO 
name | character varying | None | YES 
uniquename | text | None | NO 
residues | text | None | YES 
seqlen | bigint | None | YES 
md5checksum | character | None | YES 
type_id | bigint | None | NO 
is_analysis | boolean | false | NO 
is_obsolete | boolean | false | NO 
timeaccessioned | timestamp without time zone | now() | NO 
timelastmodified | timestamp without time zone | now() | NO 

### feature_contact 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_contact_id | bigint | nextval('chado.feature_contact_feature_contact_id_seq'::regclass) | NO 
feature_id | bigint | None | NO 
contact_id | bigint | None | NO 

### feature_contains 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
subject_id | bigint | None | YES 
object_id | bigint | None | YES 

### feature_cvterm 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_cvterm_id | bigint | nextval('chado.feature_cvterm_feature_cvterm_id_seq'::regclass) | NO 
feature_id | bigint | None | NO 
cvterm_id | bigint | None | NO 
pub_id | bigint | None | NO 
is_not | boolean | false | NO 
rank | integer | 0 | NO 

### feature_cvterm_dbxref 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_cvterm_dbxref_id | bigint | nextval('chado.feature_cvterm_dbxref_feature_cvterm_dbxref_id_seq'::regclass) | NO 
feature_cvterm_id | bigint | None | NO 
dbxref_id | bigint | None | NO 

### feature_cvterm_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_cvterm_pub_id | bigint | nextval('chado.feature_cvterm_pub_feature_cvterm_pub_id_seq'::regclass) | NO 
feature_cvterm_id | bigint | None | NO 
pub_id | bigint | None | NO 

### feature_cvtermprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_cvtermprop_id | bigint | nextval('chado.feature_cvtermprop_feature_cvtermprop_id_seq'::regclass) | NO 
feature_cvterm_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### feature_dbxref 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_dbxref_id | bigint | nextval('chado.feature_dbxref_feature_dbxref_id_seq'::regclass) | NO 
feature_id | bigint | None | NO 
dbxref_id | bigint | None | NO 
is_current | boolean | true | NO 

### feature_difference 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
subject_id | bigint | None | YES 
object_id | bigint | None | YES 
srcfeature_id | smallint | None | YES 
fmin | bigint | None | YES 
fmax | bigint | None | YES 
strand | bigint | None | YES 

### feature_disjoint 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
subject_id | bigint | None | YES 
object_id | bigint | None | YES 

### feature_distance 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
subject_id | bigint | None | YES 
object_id | bigint | None | YES 
srcfeature_id | bigint | None | YES 
subject_strand | smallint | None | YES 
object_strand | smallint | None | YES 
distance | bigint | None | YES 

### feature_expression 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_expression_id | bigint | nextval('chado.feature_expression_feature_expression_id_seq'::regclass) | NO 
expression_id | bigint | None | NO 
feature_id | bigint | None | NO 
pub_id | bigint | None | NO 

### feature_expressionprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_expressionprop_id | bigint | nextval('chado.feature_expressionprop_feature_expressionprop_id_seq'::regclass) | NO 
feature_expression_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### feature_genotype 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_genotype_id | bigint | nextval('chado.feature_genotype_feature_genotype_id_seq'::regclass) | NO 
feature_id | bigint | None | NO 
genotype_id | bigint | None | NO 
chromosome_id | bigint | None | YES 
rank | integer | None | NO 
cgroup | integer | None | NO 
cvterm_id | bigint | None | NO 

### feature_intersection 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
subject_id | bigint | None | YES 
object_id | bigint | None | YES 
srcfeature_id | bigint | None | YES 
subject_strand | smallint | None | YES 
object_strand | smallint | None | YES 
fmin | bigint | None | YES 
fmax | bigint | None | YES 

### feature_meets 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
subject_id | bigint | None | YES 
object_id | bigint | None | YES 

### feature_meets_on_same_strand 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
subject_id | bigint | None | YES 
object_id | bigint | None | YES 

### feature_phenotype 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_phenotype_id | bigint | nextval('chado.feature_phenotype_feature_phenotype_id_seq'::regclass) | NO 
feature_id | bigint | None | NO 
phenotype_id | bigint | None | NO 

### feature_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_pub_id | bigint | nextval('chado.feature_pub_feature_pub_id_seq'::regclass) | NO 
feature_id | bigint | None | NO 
pub_id | bigint | None | NO 

### feature_pubprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_pubprop_id | bigint | nextval('chado.feature_pubprop_feature_pubprop_id_seq'::regclass) | NO 
feature_pub_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### feature_relationship 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_relationship_id | bigint | nextval('chado.feature_relationship_feature_relationship_id_seq'::regclass) | NO 
subject_id | bigint | None | NO 
object_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### feature_relationship_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_relationship_pub_id | bigint | nextval('chado.feature_relationship_pub_feature_relationship_pub_id_seq'::regclass) | NO 
feature_relationship_id | bigint | None | NO 
pub_id | bigint | None | NO 

### feature_relationshipprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_relationshipprop_id | bigint | nextval('chado.feature_relationshipprop_feature_relationshipprop_id_seq'::regclass) | NO 
feature_relationship_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### feature_relationshipprop_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_relationshipprop_pub_id | bigint | nextval('chado.feature_relationshipprop_pub_feature_relationshipprop_pub_i_seq'::regclass) | NO 
feature_relationshipprop_id | bigint | None | NO 
pub_id | bigint | None | NO 

### feature_synonym 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_synonym_id | bigint | nextval('chado.feature_synonym_feature_synonym_id_seq'::regclass) | NO 
synonym_id | bigint | None | NO 
feature_id | bigint | None | NO 
pub_id | bigint | None | NO 
is_current | boolean | false | NO 
is_internal | boolean | false | NO 

### feature_union 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
subject_id | bigint | None | YES 
object_id | bigint | None | YES 
srcfeature_id | bigint | None | YES 
subject_strand | smallint | None | YES 
object_strand | smallint | None | YES 
fmin | bigint | None | YES 
fmax | bigint | None | YES 

### featureloc 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
featureloc_id | bigint | nextval('chado.featureloc_featureloc_id_seq'::regclass) | NO 
feature_id | bigint | None | NO 
srcfeature_id | bigint | None | YES 
fmin | bigint | None | YES 
is_fmin_partial | boolean | false | NO 
fmax | bigint | None | YES 
is_fmax_partial | boolean | false | NO 
strand | smallint | None | YES 
phase | integer | None | YES 
residue_info | text | None | YES 
locgroup | integer | 0 | NO 
rank | integer | 0 | NO 

### featureloc_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
featureloc_pub_id | bigint | nextval('chado.featureloc_pub_featureloc_pub_id_seq'::regclass) | NO 
featureloc_id | bigint | None | NO 
pub_id | bigint | None | NO 

### featuremap 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
featuremap_id | bigint | nextval('chado.featuremap_featuremap_id_seq'::regclass) | NO 
name | character varying | None | YES 
description | text | None | YES 
unittype_id | bigint | None | YES 

### featuremap_contact 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
featuremap_contact_id | bigint | nextval('chado.featuremap_contact_featuremap_contact_id_seq'::regclass) | NO 
featuremap_id | bigint | None | NO 
contact_id | bigint | None | NO 

### featuremap_dbxref 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
featuremap_dbxref_id | bigint | nextval('chado.featuremap_dbxref_featuremap_dbxref_id_seq'::regclass) | NO 
featuremap_id | bigint | None | NO 
dbxref_id | bigint | None | NO 
is_current | boolean | true | NO 

### featuremap_organism 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
featuremap_organism_id | bigint | nextval('chado.featuremap_organism_featuremap_organism_id_seq'::regclass) | NO 
featuremap_id | bigint | None | NO 
organism_id | bigint | None | NO 

### featuremap_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
featuremap_pub_id | bigint | nextval('chado.featuremap_pub_featuremap_pub_id_seq'::regclass) | NO 
featuremap_id | bigint | None | NO 
pub_id | bigint | None | NO 

### featuremapprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
featuremapprop_id | bigint | nextval('chado.featuremapprop_featuremapprop_id_seq'::regclass) | NO 
featuremap_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### featurepos 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
featurepos_id | bigint | nextval('chado.featurepos_featurepos_id_seq'::regclass) | NO 
featuremap_id | bigint | None | NO 
feature_id | bigint | None | NO 
map_feature_id | bigint | None | NO 
mappos | double precision | None | NO 

### featureposprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
featureposprop_id | bigint | nextval('chado.featureposprop_featureposprop_id_seq'::regclass) | NO 
featurepos_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### featureprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
featureprop_id | bigint | nextval('chado.featureprop_featureprop_id_seq'::regclass) | NO 
feature_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### featureprop_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
featureprop_pub_id | bigint | nextval('chado.featureprop_pub_featureprop_pub_id_seq'::regclass) | NO 
featureprop_id | bigint | None | NO 
pub_id | bigint | None | NO 

### featurerange 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
featurerange_id | bigint | nextval('chado.featurerange_featurerange_id_seq'::regclass) | NO 
featuremap_id | bigint | None | NO 
feature_id | bigint | None | NO 
leftstartf_id | bigint | None | NO 
leftendf_id | bigint | None | YES 
rightstartf_id | bigint | None | YES 
rightendf_id | bigint | None | NO 
rangestr | character varying | None | YES 

### featureset_meets 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
subject_id | bigint | None | YES 
object_id | bigint | None | YES 

### fnr_type 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_id | bigint | None | YES 
name | character varying | None | YES 
dbxref_id | bigint | None | YES 
type | character varying | None | YES 
residues | text | None | YES 
seqlen | bigint | None | YES 
md5checksum | character | None | YES 
type_id | bigint | None | YES 
timeaccessioned | timestamp without time zone | None | YES 
timelastmodified | timestamp without time zone | None | YES 

### fp_key 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_id | bigint | None | YES 
pkey | character varying | None | YES 
value | text | None | YES 

### genotype 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
genotype_id | bigint | nextval('chado.genotype_genotype_id_seq'::regclass) | NO 
name | text | None | YES 
uniquename | text | None | NO 
description | text | None | YES 
type_id | bigint | None | NO 

### genotypeprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
genotypeprop_id | bigint | nextval('chado.genotypeprop_genotypeprop_id_seq'::regclass) | NO 
genotype_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### gff3atts 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_id | bigint | None | YES 
type | text | None | YES 
attribute | character varying | None | YES 

### gff3view 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_id | bigint | None | YES 
ref | character varying | None | YES 
source | character varying | None | YES 
type | character varying | None | YES 
fstart | bigint | None | YES 
fend | bigint | None | YES 
score | text | None | YES 
strand | text | None | YES 
phase | text | None | YES 
seqlen | bigint | None | YES 
name | character varying | None | YES 
organism_id | bigint | None | YES 

### gffatts 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_id | bigint | None | YES 
type | text | None | YES 
attribute | character varying | None | YES 

### intron_combined_view 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
exon1_id | bigint | None | YES 
exon2_id | bigint | None | YES 
fmin | bigint | None | YES 
fmax | bigint | None | YES 
strand | smallint | None | YES 
srcfeature_id | bigint | None | YES 
intron_rank | integer | None | YES 
transcript_id | bigint | None | YES 

### intronloc_view 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
exon1_id | bigint | None | YES 
exon2_id | bigint | None | YES 
fmin | bigint | None | YES 
fmax | bigint | None | YES 
strand | smallint | None | YES 
srcfeature_id | bigint | None | YES 

### library 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
library_id | bigint | nextval('chado.library_library_id_seq'::regclass) | NO 
organism_id | bigint | None | NO 
name | character varying | None | YES 
uniquename | text | None | NO 
type_id | bigint | None | NO 
is_obsolete | integer | 0 | NO 
timeaccessioned | timestamp without time zone | now() | NO 
timelastmodified | timestamp without time zone | now() | NO 

### library_contact 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
library_contact_id | bigint | nextval('chado.library_contact_library_contact_id_seq'::regclass) | NO 
library_id | bigint | None | NO 
contact_id | bigint | None | NO 

### library_cvterm 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
library_cvterm_id | bigint | nextval('chado.library_cvterm_library_cvterm_id_seq'::regclass) | NO 
library_id | bigint | None | NO 
cvterm_id | bigint | None | NO 
pub_id | bigint | None | NO 

### library_dbxref 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
library_dbxref_id | bigint | nextval('chado.library_dbxref_library_dbxref_id_seq'::regclass) | NO 
library_id | bigint | None | NO 
dbxref_id | bigint | None | NO 
is_current | boolean | true | NO 

### library_expression 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
library_expression_id | bigint | nextval('chado.library_expression_library_expression_id_seq'::regclass) | NO 
library_id | bigint | None | NO 
expression_id | bigint | None | NO 
pub_id | bigint | None | NO 

### library_expressionprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
library_expressionprop_id | bigint | nextval('chado.library_expressionprop_library_expressionprop_id_seq'::regclass) | NO 
library_expression_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### library_feature 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
library_feature_id | bigint | nextval('chado.library_feature_library_feature_id_seq'::regclass) | NO 
library_id | bigint | None | NO 
feature_id | bigint | None | NO 

### library_feature_count 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
library_id | bigint | None | NO 
name | character varying | None | NO 
num_features | integer | None | NO 
feature_type | character varying | None | NO 

### library_featureprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
library_featureprop_id | bigint | nextval('chado.library_featureprop_library_featureprop_id_seq'::regclass) | NO 
library_feature_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### library_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
library_pub_id | bigint | nextval('chado.library_pub_library_pub_id_seq'::regclass) | NO 
library_id | bigint | None | NO 
pub_id | bigint | None | NO 

### library_relationship 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
library_relationship_id | bigint | nextval('chado.library_relationship_library_relationship_id_seq'::regclass) | NO 
subject_id | bigint | None | NO 
object_id | bigint | None | NO 
type_id | bigint | None | NO 

### library_relationship_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
library_relationship_pub_id | bigint | nextval('chado.library_relationship_pub_library_relationship_pub_id_seq'::regclass) | NO 
library_relationship_id | bigint | None | NO 
pub_id | bigint | None | NO 

### library_synonym 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
library_synonym_id | bigint | nextval('chado.library_synonym_library_synonym_id_seq'::regclass) | NO 
synonym_id | bigint | None | NO 
library_id | bigint | None | NO 
pub_id | bigint | None | NO 
is_current | boolean | true | NO 
is_internal | boolean | false | NO 

### libraryprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
libraryprop_id | bigint | nextval('chado.libraryprop_libraryprop_id_seq'::regclass) | NO 
library_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### libraryprop_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
libraryprop_pub_id | bigint | nextval('chado.libraryprop_pub_libraryprop_pub_id_seq'::regclass) | NO 
libraryprop_id | bigint | None | NO 
pub_id | bigint | None | NO 

### magedocumentation 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
magedocumentation_id | bigint | nextval('chado.magedocumentation_magedocumentation_id_seq'::regclass) | NO 
mageml_id | bigint | None | NO 
tableinfo_id | bigint | None | NO 
row_id | integer | None | NO 
mageidentifier | text | None | NO 

### mageml 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
mageml_id | bigint | nextval('chado.mageml_mageml_id_seq'::regclass) | NO 
mage_package | text | None | NO 
mage_ml | text | None | NO 

### materialized_view 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
materialized_view_id | integer | nextval('chado.materialized_view_materialized_view_id_seq'::regclass) | NO 
last_update | timestamp without time zone | None | YES 
refresh_time | integer | None | YES 
name | character varying | None | YES 
mv_schema | character varying | None | YES 
mv_table | character varying | None | YES 
mv_specs | text | None | YES 
indexed | text | None | YES 
query | text | None | YES 
special_index | text | None | YES 

### nd_experiment 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_experiment_id | bigint | nextval('chado.nd_experiment_nd_experiment_id_seq'::regclass) | NO 
nd_geolocation_id | bigint | None | NO 
type_id | bigint | None | NO 

### nd_experiment_analysis 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_experiment_analysis_id | bigint | nextval('chado.nd_experiment_analysis_nd_experiment_analysis_id_seq'::regclass) | NO 
nd_experiment_id | bigint | None | NO 
analysis_id | bigint | None | NO 
type_id | bigint | None | YES 

### nd_experiment_contact 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_experiment_contact_id | bigint | nextval('chado.nd_experiment_contact_nd_experiment_contact_id_seq'::regclass) | NO 
nd_experiment_id | bigint | None | NO 
contact_id | bigint | None | NO 

### nd_experiment_dbxref 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_experiment_dbxref_id | bigint | nextval('chado.nd_experiment_dbxref_nd_experiment_dbxref_id_seq'::regclass) | NO 
nd_experiment_id | bigint | None | NO 
dbxref_id | bigint | None | NO 

### nd_experiment_genotype 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_experiment_genotype_id | bigint | nextval('chado.nd_experiment_genotype_nd_experiment_genotype_id_seq'::regclass) | NO 
nd_experiment_id | bigint | None | NO 
genotype_id | bigint | None | NO 

### nd_experiment_phenotype 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_experiment_phenotype_id | bigint | nextval('chado.nd_experiment_phenotype_nd_experiment_phenotype_id_seq'::regclass) | NO 
nd_experiment_id | bigint | None | NO 
phenotype_id | bigint | None | NO 

### nd_experiment_project 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_experiment_project_id | bigint | nextval('chado.nd_experiment_project_nd_experiment_project_id_seq'::regclass) | NO 
project_id | bigint | None | NO 
nd_experiment_id | bigint | None | NO 

### nd_experiment_protocol 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_experiment_protocol_id | bigint | nextval('chado.nd_experiment_protocol_nd_experiment_protocol_id_seq'::regclass) | NO 
nd_experiment_id | bigint | None | NO 
nd_protocol_id | bigint | None | NO 

### nd_experiment_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_experiment_pub_id | bigint | nextval('chado.nd_experiment_pub_nd_experiment_pub_id_seq'::regclass) | NO 
nd_experiment_id | bigint | None | NO 
pub_id | bigint | None | NO 

### nd_experiment_stock 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_experiment_stock_id | bigint | nextval('chado.nd_experiment_stock_nd_experiment_stock_id_seq'::regclass) | NO 
nd_experiment_id | bigint | None | NO 
stock_id | bigint | None | NO 
type_id | bigint | None | NO 

### nd_experiment_stock_dbxref 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_experiment_stock_dbxref_id | bigint | nextval('chado.nd_experiment_stock_dbxref_nd_experiment_stock_dbxref_id_seq'::regclass) | NO 
nd_experiment_stock_id | bigint | None | NO 
dbxref_id | bigint | None | NO 

### nd_experiment_stockprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_experiment_stockprop_id | bigint | nextval('chado.nd_experiment_stockprop_nd_experiment_stockprop_id_seq'::regclass) | NO 
nd_experiment_stock_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### nd_experimentprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_experimentprop_id | bigint | nextval('chado.nd_experimentprop_nd_experimentprop_id_seq'::regclass) | NO 
nd_experiment_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### nd_geolocation 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_geolocation_id | bigint | nextval('chado.nd_geolocation_nd_geolocation_id_seq'::regclass) | NO 
description | text | None | YES 
latitude | real | None | YES 
longitude | real | None | YES 
geodetic_datum | character varying | None | YES 
altitude | real | None | YES 

### nd_geolocationprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_geolocationprop_id | bigint | nextval('chado.nd_geolocationprop_nd_geolocationprop_id_seq'::regclass) | NO 
nd_geolocation_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### nd_protocol 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_protocol_id | bigint | nextval('chado.nd_protocol_nd_protocol_id_seq'::regclass) | NO 
name | character varying | None | NO 
type_id | bigint | None | NO 

### nd_protocol_reagent 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_protocol_reagent_id | bigint | nextval('chado.nd_protocol_reagent_nd_protocol_reagent_id_seq'::regclass) | NO 
nd_protocol_id | bigint | None | NO 
reagent_id | bigint | None | NO 
type_id | bigint | None | NO 

### nd_protocolprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_protocolprop_id | bigint | nextval('chado.nd_protocolprop_nd_protocolprop_id_seq'::regclass) | NO 
nd_protocol_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### nd_reagent 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_reagent_id | bigint | nextval('chado.nd_reagent_nd_reagent_id_seq'::regclass) | NO 
name | character varying | None | NO 
type_id | bigint | None | NO 
feature_id | bigint | None | YES 

### nd_reagent_relationship 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_reagent_relationship_id | bigint | nextval('chado.nd_reagent_relationship_nd_reagent_relationship_id_seq'::regclass) | NO 
subject_reagent_id | bigint | None | NO 
object_reagent_id | bigint | None | NO 
type_id | bigint | None | NO 

### nd_reagentprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
nd_reagentprop_id | bigint | nextval('chado.nd_reagentprop_nd_reagentprop_id_seq'::regclass) | NO 
nd_reagent_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### onto_term_submit 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
onto_term_submit_id | integer | nextval('chado.onto_term_submit_onto_term_submit_id_seq'::regclass) | NO 
term_name | character varying | None | NO 
definition | text | None | NO 
definition_ref | character varying | None | NO 
term_xref | character varying | None | YES 
type_id | integer | None | NO 
seealso_url | character varying | None | YES 
contact_name | text | None | YES 
contact_email | text | None | YES 
comments | text | None | YES 
parent_cvterm_id_1 | integer | None | YES 
parent_cvterm_name_1 | text | None | YES 
relation_cvterm_id_1 | integer | None | YES 
relation_cvterm_name_1 | text | None | YES 
parent_cvterm_id_2 | integer | None | YES 
parent_cvterm_name_2 | text | None | YES 
relation_cvterm_id_2 | integer | None | YES 
relation_cvterm_name_2 | text | None | YES 
parent_cvterm_id_3 | integer | None | YES 
parent_cvterm_name_3 | text | None | YES 
relation_cvterm_id_3 | integer | None | YES 
relation_cvterm_name_3 | text | None | YES 

### onto_term_submitprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
onto_term_submitprop_id | integer | nextval('chado.onto_term_submitprop_onto_term_submitprop_id_seq'::regclass) | NO 
onto_term_submit_id | integer | None | NO 
value | integer | None | NO 
type_id | integer | None | YES 
rank | integer | None | NO 

### organism 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
organism_id | bigint | nextval('chado.organism_organism_id_seq'::regclass) | NO 
abbreviation | character varying | None | YES 
genus | character varying | None | NO 
species | character varying | None | NO 
common_name | character varying | None | YES 
infraspecific_name | character varying | None | YES 
type_id | bigint | None | YES 
comment | text | None | YES 

### organism_cvterm 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
organism_cvterm_id | bigint | nextval('chado.organism_cvterm_organism_cvterm_id_seq'::regclass) | NO 
organism_id | bigint | None | NO 
cvterm_id | bigint | None | NO 
rank | integer | 0 | NO 
pub_id | bigint | None | NO 

### organism_cvtermprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
organism_cvtermprop_id | bigint | nextval('chado.organism_cvtermprop_organism_cvtermprop_id_seq'::regclass) | NO 
organism_cvterm_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### organism_dbxref 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
organism_dbxref_id | bigint | nextval('chado.organism_dbxref_organism_dbxref_id_seq'::regclass) | NO 
organism_id | bigint | None | NO 
dbxref_id | bigint | None | NO 

### organism_feature_count 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
organism_id | bigint | None | NO 
genus | character varying | None | NO 
species | character varying | None | NO 
common_name | character varying | None | YES 
num_features | integer | None | NO 
cvterm_id | bigint | None | NO 
feature_type | character varying | None | NO 

### organism_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
organism_pub_id | bigint | nextval('chado.organism_pub_organism_pub_id_seq'::regclass) | NO 
organism_id | bigint | None | NO 
pub_id | bigint | None | NO 

### organism_relationship 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
organism_relationship_id | bigint | nextval('chado.organism_relationship_organism_relationship_id_seq'::regclass) | NO 
subject_id | bigint | None | NO 
object_id | bigint | None | NO 
type_id | bigint | None | NO 
rank | integer | 0 | NO 

### organism_stock_count 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
organism_id | bigint | None | NO 
genus | character varying | None | NO 
species | character varying | None | NO 
common_name | character varying | None | YES 
num_stocks | integer | None | NO 
cvterm_id | bigint | None | NO 
stock_type | character varying | None | NO 

### organism_unigene_mview 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
analysis_id | integer | None | NO 
organism_id | integer | None | NO 

### organismprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
organismprop_id | bigint | nextval('chado.organismprop_organismprop_id_seq'::regclass) | NO 
organism_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### organismprop_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
organismprop_pub_id | bigint | nextval('chado.organismprop_pub_organismprop_pub_id_seq'::regclass) | NO 
organismprop_id | bigint | None | NO 
pub_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### phendesc 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
phendesc_id | bigint | nextval('chado.phendesc_phendesc_id_seq'::regclass) | NO 
genotype_id | bigint | None | NO 
environment_id | bigint | None | NO 
description | text | None | NO 
type_id | bigint | None | NO 
pub_id | bigint | None | NO 

### phenotype 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
phenotype_id | bigint | nextval('chado.phenotype_phenotype_id_seq'::regclass) | NO 
uniquename | text | None | NO 
name | text | None | YES 
observable_id | bigint | None | YES 
attr_id | bigint | None | YES 
value | text | None | YES 
cvalue_id | bigint | None | YES 
assay_id | bigint | None | YES 

### phenotype_comparison 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
phenotype_comparison_id | bigint | nextval('chado.phenotype_comparison_phenotype_comparison_id_seq'::regclass) | NO 
genotype1_id | bigint | None | NO 
environment1_id | bigint | None | NO 
genotype2_id | bigint | None | NO 
environment2_id | bigint | None | NO 
phenotype1_id | bigint | None | NO 
phenotype2_id | bigint | None | YES 
pub_id | bigint | None | NO 
organism_id | bigint | None | NO 

### phenotype_comparison_cvterm 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
phenotype_comparison_cvterm_id | bigint | nextval('chado.phenotype_comparison_cvterm_phenotype_comparison_cvterm_id_seq'::regclass) | NO 
phenotype_comparison_id | bigint | None | NO 
cvterm_id | bigint | None | NO 
pub_id | bigint | None | NO 
rank | integer | 0 | NO 

### phenotype_cvterm 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
phenotype_cvterm_id | bigint | nextval('chado.phenotype_cvterm_phenotype_cvterm_id_seq'::regclass) | NO 
phenotype_id | bigint | None | NO 
cvterm_id | bigint | None | NO 
rank | integer | 0 | NO 

### phenotypeprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
phenotypeprop_id | bigint | nextval('chado.phenotypeprop_phenotypeprop_id_seq'::regclass) | NO 
phenotype_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### phenstatement 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
phenstatement_id | bigint | nextval('chado.phenstatement_phenstatement_id_seq'::regclass) | NO 
genotype_id | bigint | None | NO 
environment_id | bigint | None | NO 
phenotype_id | bigint | None | NO 
type_id | bigint | None | NO 
pub_id | bigint | None | NO 

### phylonode 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
phylonode_id | bigint | nextval('chado.phylonode_phylonode_id_seq'::regclass) | NO 
phylotree_id | bigint | None | NO 
parent_phylonode_id | bigint | None | YES 
left_idx | integer | None | NO 
right_idx | integer | None | NO 
type_id | bigint | None | YES 
feature_id | bigint | None | YES 
label | character varying | None | YES 
distance | double precision | None | YES 

### phylonode_dbxref 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
phylonode_dbxref_id | bigint | nextval('chado.phylonode_dbxref_phylonode_dbxref_id_seq'::regclass) | NO 
phylonode_id | bigint | None | NO 
dbxref_id | bigint | None | NO 

### phylonode_organism 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
phylonode_organism_id | bigint | nextval('chado.phylonode_organism_phylonode_organism_id_seq'::regclass) | NO 
phylonode_id | bigint | None | NO 
organism_id | bigint | None | NO 

### phylonode_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
phylonode_pub_id | bigint | nextval('chado.phylonode_pub_phylonode_pub_id_seq'::regclass) | NO 
phylonode_id | bigint | None | NO 
pub_id | bigint | None | NO 

### phylonode_relationship 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
phylonode_relationship_id | bigint | nextval('chado.phylonode_relationship_phylonode_relationship_id_seq'::regclass) | NO 
subject_id | bigint | None | NO 
object_id | bigint | None | NO 
type_id | bigint | None | NO 
rank | integer | None | YES 
phylotree_id | bigint | None | NO 

### phylonodeprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
phylonodeprop_id | bigint | nextval('chado.phylonodeprop_phylonodeprop_id_seq'::regclass) | NO 
phylonode_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | ''::text | NO 
rank | integer | 0 | NO 

### phylotree 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
phylotree_id | bigint | nextval('chado.phylotree_phylotree_id_seq'::regclass) | NO 
dbxref_id | bigint | None | NO 
name | character varying | None | YES 
type_id | bigint | None | YES 
analysis_id | bigint | None | YES 
comment | text | None | YES 

### phylotree_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
phylotree_pub_id | bigint | nextval('chado.phylotree_pub_phylotree_pub_id_seq'::regclass) | NO 
phylotree_id | bigint | None | NO 
pub_id | bigint | None | NO 

### phylotreeprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
phylotreeprop_id | bigint | nextval('chado.phylotreeprop_phylotreeprop_id_seq'::regclass) | NO 
phylotree_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### project 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
project_id | bigint | nextval('chado.project_project_id_seq'::regclass) | NO 
name | character varying | None | NO 
description | text | None | YES 

### project_analysis 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
project_analysis_id | bigint | nextval('chado.project_analysis_project_analysis_id_seq'::regclass) | NO 
project_id | bigint | None | NO 
analysis_id | bigint | None | NO 
rank | integer | 0 | NO 

### project_contact 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
project_contact_id | bigint | nextval('chado.project_contact_project_contact_id_seq'::regclass) | NO 
project_id | bigint | None | NO 
contact_id | bigint | None | NO 

### project_dbxref 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
project_dbxref_id | bigint | nextval('chado.project_dbxref_project_dbxref_id_seq'::regclass) | NO 
project_id | bigint | None | NO 
dbxref_id | bigint | None | NO 
is_current | boolean | true | NO 

### project_feature 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
project_feature_id | bigint | nextval('chado.project_feature_project_feature_id_seq'::regclass) | NO 
feature_id | bigint | None | NO 
project_id | bigint | None | NO 

### project_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
project_pub_id | bigint | nextval('chado.project_pub_project_pub_id_seq'::regclass) | NO 
project_id | bigint | None | NO 
pub_id | bigint | None | NO 

### project_relationship 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
project_relationship_id | bigint | nextval('chado.project_relationship_project_relationship_id_seq'::regclass) | NO 
subject_project_id | bigint | None | NO 
object_project_id | bigint | None | NO 
type_id | bigint | None | NO 

### project_stock 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
project_stock_id | bigint | nextval('chado.project_stock_project_stock_id_seq'::regclass) | NO 
stock_id | bigint | None | NO 
project_id | bigint | None | NO 

### projectprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
projectprop_id | bigint | nextval('chado.projectprop_projectprop_id_seq'::regclass) | NO 
project_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### protein_coding_gene 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_id | bigint | None | YES 
dbxref_id | bigint | None | YES 
organism_id | bigint | None | YES 
name | character varying | None | YES 
uniquename | text | None | YES 
residues | text | None | YES 
seqlen | bigint | None | YES 
md5checksum | character | None | YES 
type_id | bigint | None | YES 
is_analysis | boolean | None | YES 
is_obsolete | boolean | None | YES 
timeaccessioned | timestamp without time zone | None | YES 
timelastmodified | timestamp without time zone | None | YES 

### protocol 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
protocol_id | bigint | nextval('chado.protocol_protocol_id_seq'::regclass) | NO 
type_id | bigint | None | NO 
pub_id | bigint | None | YES 
dbxref_id | bigint | None | YES 
name | text | None | NO 
uri | text | None | YES 
protocoldescription | text | None | YES 
hardwaredescription | text | None | YES 
softwaredescription | text | None | YES 

### protocolparam 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
protocolparam_id | bigint | nextval('chado.protocolparam_protocolparam_id_seq'::regclass) | NO 
protocol_id | bigint | None | NO 
name | text | None | NO 
datatype_id | bigint | None | YES 
unittype_id | bigint | None | YES 
value | text | None | YES 
rank | integer | 0 | NO 

### pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
pub_id | bigint | nextval('chado.pub_pub_id_seq'::regclass) | NO 
title | text | None | YES 
volumetitle | text | None | YES 
volume | character varying | None | YES 
series_name | character varying | None | YES 
issue | character varying | None | YES 
pyear | character varying | None | YES 
pages | character varying | None | YES 
miniref | character varying | None | YES 
uniquename | text | None | NO 
type_id | bigint | None | NO 
is_obsolete | boolean | false | YES 
publisher | character varying | None | YES 
pubplace | character varying | None | YES 

### pub_dbxref 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
pub_dbxref_id | bigint | nextval('chado.pub_dbxref_pub_dbxref_id_seq'::regclass) | NO 
pub_id | bigint | None | NO 
dbxref_id | bigint | None | NO 
is_current | boolean | true | NO 

### pub_relationship 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
pub_relationship_id | bigint | nextval('chado.pub_relationship_pub_relationship_id_seq'::regclass) | NO 
subject_id | bigint | None | NO 
object_id | bigint | None | NO 
type_id | bigint | None | NO 

### pubauthor 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
pubauthor_id | bigint | nextval('chado.pubauthor_pubauthor_id_seq'::regclass) | NO 
pub_id | bigint | None | NO 
rank | integer | None | NO 
editor | boolean | false | YES 
surname | character varying | None | NO 
givennames | character varying | None | YES 
suffix | character varying | None | YES 

### pubauthor_contact 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
pubauthor_contact_id | bigint | nextval('chado.pubauthor_contact_pubauthor_contact_id_seq'::regclass) | NO 
contact_id | bigint | None | NO 
pubauthor_id | bigint | None | NO 

### pubprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
pubprop_id | bigint | nextval('chado.pubprop_pubprop_id_seq'::regclass) | NO 
pub_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | NO 
rank | integer | None | YES 

### quantification 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
quantification_id | bigint | nextval('chado.quantification_quantification_id_seq'::regclass) | NO 
acquisition_id | bigint | None | NO 
operator_id | bigint | None | YES 
protocol_id | bigint | None | YES 
analysis_id | bigint | None | NO 
quantificationdate | timestamp without time zone | now() | YES 
name | text | None | YES 
uri | text | None | YES 

### quantification_relationship 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
quantification_relationship_id | bigint | nextval('chado.quantification_relationship_quantification_relationship_id_seq'::regclass) | NO 
subject_id | bigint | None | NO 
type_id | bigint | None | NO 
object_id | bigint | None | NO 

### quantificationprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
quantificationprop_id | bigint | nextval('chado.quantificationprop_quantificationprop_id_seq'::regclass) | NO 
quantification_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### stats_paths_to_root 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
cvterm_id | bigint | None | YES 
total_paths | bigint | None | YES 
avg_distance | numeric | None | YES 
min_distance | integer | None | YES 
max_distance | integer | None | YES 

### stock 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stock_id | bigint | nextval('chado.stock_stock_id_seq'::regclass) | NO 
dbxref_id | bigint | None | YES 
organism_id | bigint | None | YES 
name | character varying | None | YES 
uniquename | text | None | NO 
description | text | None | YES 
type_id | bigint | None | NO 
is_obsolete | boolean | false | NO 

### stock_cvterm 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stock_cvterm_id | bigint | nextval('chado.stock_cvterm_stock_cvterm_id_seq'::regclass) | NO 
stock_id | bigint | None | NO 
cvterm_id | bigint | None | NO 
pub_id | bigint | None | NO 
is_not | boolean | false | NO 
rank | integer | 0 | NO 

### stock_cvtermprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stock_cvtermprop_id | bigint | nextval('chado.stock_cvtermprop_stock_cvtermprop_id_seq'::regclass) | NO 
stock_cvterm_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### stock_dbxref 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stock_dbxref_id | bigint | nextval('chado.stock_dbxref_stock_dbxref_id_seq'::regclass) | NO 
stock_id | bigint | None | NO 
dbxref_id | bigint | None | NO 
is_current | boolean | true | NO 

### stock_dbxrefprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stock_dbxrefprop_id | bigint | nextval('chado.stock_dbxrefprop_stock_dbxrefprop_id_seq'::regclass) | NO 
stock_dbxref_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### stock_feature 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stock_feature_id | bigint | nextval('chado.stock_feature_stock_feature_id_seq'::regclass) | NO 
feature_id | bigint | None | NO 
stock_id | bigint | None | NO 
type_id | bigint | None | NO 
rank | integer | 0 | NO 

### stock_featuremap 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stock_featuremap_id | bigint | nextval('chado.stock_featuremap_stock_featuremap_id_seq'::regclass) | NO 
featuremap_id | bigint | None | NO 
stock_id | bigint | None | NO 
type_id | bigint | None | YES 

### stock_genotype 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stock_genotype_id | bigint | nextval('chado.stock_genotype_stock_genotype_id_seq'::regclass) | NO 
stock_id | bigint | None | NO 
genotype_id | bigint | None | NO 

### stock_library 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stock_library_id | bigint | nextval('chado.stock_library_stock_library_id_seq'::regclass) | NO 
library_id | bigint | None | NO 
stock_id | bigint | None | NO 

### stock_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stock_pub_id | bigint | nextval('chado.stock_pub_stock_pub_id_seq'::regclass) | NO 
stock_id | bigint | None | NO 
pub_id | bigint | None | NO 

### stock_relationship 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stock_relationship_id | bigint | nextval('chado.stock_relationship_stock_relationship_id_seq'::regclass) | NO 
subject_id | bigint | None | NO 
object_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### stock_relationship_cvterm 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stock_relationship_cvterm_id | bigint | nextval('chado.stock_relationship_cvterm_stock_relationship_cvterm_id_seq'::regclass) | NO 
stock_relationship_id | bigint | None | NO 
cvterm_id | bigint | None | NO 
pub_id | bigint | None | YES 

### stock_relationship_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stock_relationship_pub_id | bigint | nextval('chado.stock_relationship_pub_stock_relationship_pub_id_seq'::regclass) | NO 
stock_relationship_id | bigint | None | NO 
pub_id | bigint | None | NO 

### stockcollection 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stockcollection_id | bigint | nextval('chado.stockcollection_stockcollection_id_seq'::regclass) | NO 
type_id | bigint | None | NO 
contact_id | bigint | None | YES 
name | character varying | None | YES 
uniquename | text | None | NO 

### stockcollection_db 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stockcollection_db_id | bigint | nextval('chado.stockcollection_db_stockcollection_db_id_seq'::regclass) | NO 
stockcollection_id | bigint | None | NO 
db_id | bigint | None | NO 

### stockcollection_stock 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stockcollection_stock_id | bigint | nextval('chado.stockcollection_stock_stockcollection_stock_id_seq'::regclass) | NO 
stockcollection_id | bigint | None | NO 
stock_id | bigint | None | NO 

### stockcollectionprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stockcollectionprop_id | bigint | nextval('chado.stockcollectionprop_stockcollectionprop_id_seq'::regclass) | NO 
stockcollection_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### stockprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stockprop_id | bigint | nextval('chado.stockprop_stockprop_id_seq'::regclass) | NO 
stock_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### stockprop_pub 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
stockprop_pub_id | bigint | nextval('chado.stockprop_pub_stockprop_pub_id_seq'::regclass) | NO 
stockprop_id | bigint | None | NO 
pub_id | bigint | None | NO 

### study 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
study_id | bigint | nextval('chado.study_study_id_seq'::regclass) | NO 
contact_id | bigint | None | NO 
pub_id | bigint | None | YES 
dbxref_id | bigint | None | YES 
name | text | None | NO 
description | text | None | YES 

### study_assay 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
study_assay_id | bigint | nextval('chado.study_assay_study_assay_id_seq'::regclass) | NO 
study_id | bigint | None | NO 
assay_id | bigint | None | NO 

### studydesign 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
studydesign_id | bigint | nextval('chado.studydesign_studydesign_id_seq'::regclass) | NO 
study_id | bigint | None | NO 
description | text | None | YES 

### studydesignprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
studydesignprop_id | bigint | nextval('chado.studydesignprop_studydesignprop_id_seq'::regclass) | NO 
studydesign_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### studyfactor 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
studyfactor_id | bigint | nextval('chado.studyfactor_studyfactor_id_seq'::regclass) | NO 
studydesign_id | bigint | None | NO 
type_id | bigint | None | YES 
name | text | None | NO 
description | text | None | YES 

### studyfactorvalue 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
studyfactorvalue_id | bigint | nextval('chado.studyfactorvalue_studyfactorvalue_id_seq'::regclass) | NO 
studyfactor_id | bigint | None | NO 
assay_id | bigint | None | NO 
factorvalue | text | None | YES 
name | text | None | YES 
rank | integer | 0 | NO 

### studyprop 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
studyprop_id | bigint | nextval('chado.studyprop_studyprop_id_seq'::regclass) | NO 
study_id | bigint | None | NO 
type_id | bigint | None | NO 
value | text | None | YES 
rank | integer | 0 | NO 

### studyprop_feature 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
studyprop_feature_id | bigint | nextval('chado.studyprop_feature_studyprop_feature_id_seq'::regclass) | NO 
studyprop_id | bigint | None | NO 
feature_id | bigint | None | NO 
type_id | bigint | None | YES 

### synonym 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
synonym_id | bigint | nextval('chado.synonym_synonym_id_seq'::regclass) | NO 
name | character varying | None | NO 
type_id | bigint | None | NO 
synonym_sgml | character varying | None | NO 

### tableinfo 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
tableinfo_id | bigint | nextval('chado.tableinfo_tableinfo_id_seq'::regclass) | NO 
name | character varying | None | NO 
primary_key_column | character varying | None | YES 
is_view | integer | 0 | NO 
view_on_table_id | bigint | None | YES 
superclass_table_id | bigint | None | YES 
is_updateable | integer | 1 | NO 
modification_date | date | now() | NO 

### treatment 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
treatment_id | bigint | nextval('chado.treatment_treatment_id_seq'::regclass) | NO 
rank | integer | 0 | NO 
biomaterial_id | bigint | None | NO 
type_id | bigint | None | NO 
protocol_id | bigint | None | YES 
name | text | None | YES 

### tripal_gff_temp 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_id | integer | None | NO 
organism_id | integer | None | NO 
uniquename | text | None | NO 
type_name | character varying | None | NO 

### tripal_gffcds_temp 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_id | integer | None | NO 
parent_id | integer | None | NO 
phase | integer | None | YES 
strand | integer | None | NO 
fmin | integer | None | NO 
fmax | integer | None | NO 

### tripal_gffprotein_temp 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
feature_id | integer | None | NO 
parent_id | integer | None | NO 
fmin | integer | None | NO 
fmax | integer | None | NO 

### tripal_obo_temp 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
id | character varying | None | NO 
stanza | text | None | NO 
type | character varying | None | NO 

### type_feature_count 

Column | Type | Default | Nullable 
--- | --- | --- | --- 
type | character varying | None | YES 
num_features | bigint | None | YES 

