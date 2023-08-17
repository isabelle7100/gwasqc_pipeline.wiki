Makes a fam file from the lgen we just generated and *CallRate-Gender.xlsx provided in the data files. would love to make this script able to take other files that would have sex info but that's a project for the future

Fam cols: fid, iid, father, mother, sex, case/control

if father/mother not in dataset, set to 0

sex: 1=male, 2=female, 0=unknown

case/control: 1=control, 2=case, -9 or 0 or whatever=unknown (here using 0)
