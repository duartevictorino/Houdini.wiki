##### QUICK VEX SNIPPETS

```
//OUT OF OBJECT
//

int type;

type = chi("type");

if (type == 0){

    int nr_prim;
    vector pos_geo,dir_geo,n_geo,nr_uvw;
    
    pos_geo = minpos(1,@P);
    dir_geo = pos_geo - @P;
    xyzdist(1,@P,nr_prim,nr_uvw);
    n_geo = primuv(1,"N",nr_prim,nr_uvw);
    n_geo = normalize(n_geo);
    if (dot(normalize(dir_geo),n_geo) > 0){
        @P = pos_geo;
    }
}


if (type == 1){

    float vSam;
    vector vGrad,offset;
    
    vSam = volumesample(1,0,@P);
    vGrad = volumegradient(1,0,@P);
    offset = normalize(vGrad) * -vSam;
    if (vSam < 0){
        @P += offset;
    }
}
```


