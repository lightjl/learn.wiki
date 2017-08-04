``` sql
--drop table tmp_hl_skfp_20170615;
create table tmp_hl_skfp_20170615 tablespace TS_HX_YSPZ_DATA as 
select a.rz_nsrsbh, a.skdate, a.skyf, b.fpdm, b.fphm, b.se,b.xf_nsrsbh
  from htjs.rz_skfp_djb@dbl_fwsk_khs a, htjs.rz_fpdkl_mx@dbl_fwsk_khs b
 where a.skdate >= to_date('2016-01-01', 'yyyy-mm-dd')
   and a.skdate < to_date('2017-06-01', 'yyyy-mm-dd')
   and a.fpdm = b.fpdm
   and a.fphm = b.fphm
   and b.rz_rgjz_bz = 'N';
--drop table tmp_hl_skfpnsrxx_20170615;
create table tmp_hl_skfpnsrxx_20170615 tablespace TS_HX_YSPZ_DATA as
select a.*,
       b.djxh,
       b.nsrmc,
       substr(c.swjgmc, 1, 2) ds,
       d.swjg_dm,
       d.swjgmc
  from (select a.*, min(a.skdate) OVER(PARTITION BY a.rz_nsrsbh) zxyf
          from tmp_hl_skfp_20170615 a) a,
       (select b.djxh,
               b.nsrsbh,
               b.shxydm,
               b.nsrmc,
               nvl(b.zgswskfj_dm, b.zgswj_dm) swjg_dm
          from hx_dj.dj_nsrxx b
         where b.yxbz = 'Y'
           and b.nsrmc not like '%车购税%'
           and b.kzztdjlx_dm < '1140') b,
       hx_dm_zdy.dm_gy_swjg c,
       hx_dm_zdy.dm_gy_swjg d
 where (a.rz_nsrsbh = b.nsrsbh or a.rz_nsrsbh = b.shxydm)
   and c.swjg_dm = substr(b.swjg_dm, 1, 5) || '000000'
   and d.swjg_dm = b.swjg_dm;

/*序号  认证纳税人识别号  认证纳税人名称  地市  主管税务机关  比对登记月份  
比对登记时间  发票代码  发票号码  发票税额  进项税额转出合计数  */
--drop table tmp_hl_jxzc_20170612;
create table tmp_hl_jxzc_20170612 as
select a.djxh, a.skssqq, sum(b.jxsezc) jxsezc
  from hx_sb.sb_sbb a, hx_sb.sb_zzs_ybnsr b
 where a.skssqq >= to_date('2016-01-01', 'yyyy-mm-dd')
   and a.skssqq < to_date('2017-06-01', 'yyyy-mm-dd')
   and nvl(a.zfbz_1, 'N') = 'N'
   and a.gzlx_dm_1 in ('1', '4', '5')
   and a.sbuuid = b.sbuuid
   and b.ewblxh in ('1', '3')
 group by a.djxh, a.skssqq;
--drop table tmp_hl_skjxzc_20170612;
create table tmp_hl_skjxzc_20170612 as
select a.djxh, sum(a.jxsezc) jxsezc
  from tmp_hl_jxzc_20170612 a,
       (select distinct b.djxh, b.zxyf from tmp_hl_skfpnsrxx_20170615 b) b
 where a.djxh = b.djxh
   and to_char(a.skssqq,'yyyymm') >=to_char( b.zxyf,'yyyymm')
 group by a.djxh;

create table tmp_hl_skfpxx_20170612 as 
select a.rz_nsrsbh,
       a.nsrmc,
       a.ds,
       a.swjgmc,
       a.skyf,
       a.skdate,
       a.fpdm,
       a.fphm,
       a.se,
       b.jxsezc,
       a.xf_nsrsbh,
       (select min(b.nsrmc)
          from hx_dj.dj_nsrxx b
         where b.yxbz = 'Y'
           and b.nsrmc not like '%车购税%'
           and b.kzztdjlx_dm < '1140'
           and (a.xf_nsrsbh = b.nsrsbh or a.xf_nsrsbh = b.shxydm)) xfmc,
       case
         when exists
          (select 1
                 from hx_dj.dj_nsrxx b
                where b.yxbz = 'Y'
                  and b.nsrmc not like '%车购税%'
                  and b.kzztdjlx_dm < '1140'
                  and (a.xf_nsrsbh = b.nsrsbh or a.xf_nsrsbh = b.shxydm)) then
          'Y'
         else
          'N'
       end sfsn
  from tmp_hl_skfpnsrxx_20170615 a, tmp_hl_skjxzc_20170612 b
 where a.djxh = b.djxh（+）
 order by a.ds, a.nsrmc, a.skdate, a.fpdm, a.fphm;
select * from tmp_hl_skfpxx_20170612 a order by a.ds, a.nsrmc;

select a.rz_nsrsbh, a.nsrmc, a.ds, a.swjgmc, sum(a.se), a.jxsezc
  from tmp_hl_skfpxx_20170612 a
 group by a.rz_nsrsbh, a.nsrmc, a.ds, a.swjgmc, a.jxsezc
 order by a.ds, a.nsrmc;
```