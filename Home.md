# 金税三期

- 核心征管系统
	- 一、税登（登记）
		- 纳税人基本信息表
			- 表名：HX_DJ.DJ_NSRXX
			- 关键字段

					DJXH --纳税人在核心征管内部的唯一标识
					NSRSBH,SHXYDM, 
					DJRQ, --登记日期
					DJZCLX_DM, --登记注册类型代码(个人独资及合伙企业)
					HY_DM, --行业代码
					ZGSWSKFJ_DM, --主管税务所（科、分局）代码
					ZGSWJ_DM, --主管税务局代码
					SSGLY_DM,--税收管理员代码
					
					DM_QX_SWRYSF --税务人员身份代码表

					DJZCLX_DM, --登记注册类型代码(个人独资及合伙企业)
					-- 4开头的是个体
					cyrs, -- 不太准，A取企业所得税年度申报企业基本信息表 104 
								--				SB_QYSDSNDSB_QYJBXXB CYRS
								-- B，申报主表 SB_SDS_JMHD_YJND QYCYRS_QNPJRS

					--连接税收管理员
					select SWRY_DM, RYSFMC from hx_qx.DM_QX_SWRYSF 
					where ZSFBZ = 'Y'

					nvl(ZGSWSKFJ_DM, ZGSWJ_DM) like '14414%'
					nvl(shxydm, nsrsbh) nsrsbh -- 纳税人识别号

			- 通用条件

					WHERE YXBZ = 'Y'
					AND KZZTDJLX_DM < '1140'	--课征主体登记类型代码
					AND NSRMC NOT LIKE '%车购税%'
					--AND NSRZT_DM = '03' --状态‘正常’
					--跨区财产税主体标志=’N‘

		- 税登其他常用表

				SELECT * FROM HX_DJ.DJ_NSRXX_KZ --纳税信息扩展表
				SELECT * FROM HX_DJ.DJ_TZFXX --投资方信息（合伙人投资情况）
				SELECT * FROM HX_DJ.DJ_ZJGXX --总机构信息
				SELECT * FROM HX_DJ.DJ_FZJGXX --分支机构信息（分店情况）
				SELECT * FROM HX_DJ.DJ_BGDJMX;--变更登记明细
				SELECT * FROM HX_DJ.DJ_NSRZTBGXXB;--纳税人状态变更信息表

	- 二、认定
		- 税（费）种认定信息表
			- 表名：HX_RD.RD_SFZRDXXB
			- 关键字段

					ZSXM_DM,--征收项目代码
					ZSPM_DM,--征收品目代码
					RDYXQQ,--认定有效期起
					RDYXQZ,--认定有效期止
					SBQX_DM,--申报期限代码
					NSQX_DM,--纳税期限代码
					YXBZ

			- 通用条件

					WHERE RDYXQQ < TO_DATE(‘2017-01-01’, ‘YYYY-MM-DD’) 
					AND RDYXQZ >= TO_DATE(‘2016-01-01’, ‘YYYY-MM-DD’)
					AND ZSXM_DM = ‘10101’ 
					AND NVL(YXBZ,‘Y’)=‘Y‘	--有效标志

		- 纳税人资格信息结果表
			- 表名：HX_RD.RD_NSRZGXX_JGB 
			- 关键字段

					NSRZGLX_DM	--纳税人资格类型代码
					SJZZRQ --数据中止日期

			- 一般纳税人资格通用条件

					WHERE YXQQ < TO_DATE(‘2017-01-01’, ‘YYYY-MM-DD’) 
					AND SJZZRQ >= TO_DATE(‘2016-01-01’, ‘YYYY-MM-DD’) 
					AND NSRZGLX_DM IN (‘201’,‘202’,‘203’) -- 一般纳税人
					-- 404 出口退税企业
					AND NVL(ZFBZ_1,‘N’)=’N‘

	- 三、申报
		- 常用数据表
			- 申报表
				- 表名：HX_SB.SB_SBB
				- 关键字段：

						SKSSQQ,	--税款所属期起
						SKSSQZ,	--税款所属期止
						YZPZZL_DM, --应征凭证种类代码
						YBTSE, --应补(退)税额（一般不用，比如一般纳税人，关联回）

						GZLX_DM_1 --更正类型
						select * 
						from hx_dm_qg.dm_sb_GZLX
						--一般是('1', '5') （4可能只有1条）
						

				- 通用查询条件

						WHERE SKSSQQ = TO_DATE('2017-01-01', 'YYYY-MM-DD') 
						AND SKSSQZ = TO_DATE('2017-01-31', 'YYYY-MM-DD') 
						AND nvl(ZFBZ_1,’N’) = 'N' 
						AND GZLX_DM_1 IN ('1', '4', '5') 
						AND YZPZZL_DM = ‘BDA0610606’;

			- 申报信息
				- 表名：HX_SB.SB_SBXX
				- 关键字段：
					- 除了SB_SBB中的字段外，还有
				- 通用查询条件

						WHERE SKSSQQ = TO_DATE(‘2017-01-01’, ‘YYYY-MM-DD’) 
						AND SKSSQZ = TO_DATE(‘2017-01-31’, ‘YYYY-MM-DD’) 
						AND nvl(ZFBZ_1,’N’) = ‘N’ 
						AND GZLX_DM_1 IN (‘1’, ‘4’, ‘5’) 
						AND YZPZZL_DM = ‘BDA0610606’;

			- 预缴税款信息
				- HX_SB.SB_YJSKXX
			- 征前减免
				- HX_SB.SB_ZQJM
		- 常用语句

				select * 
				from hx_sb.sb_sbb a, 
				hx_sb.sb_zzs_ybnsr b
				where a.sbuuid = b.sbuuid 
				and a.zfbz_1 <> 'Y' 
				and a.gzlx_dm_1 in ('1','4','5') --更正类型代码
				and a.skssqq = 
				and a.skssqz = 
				and a.djxh =

		- 应申报统计
			- 表名：HX_SB. SB_YSBTJ
			- 关键字段：

					ZSXM_DM,--征收项目代码
					ZSPM_DM,--征收品目代码
					ND, --年度
					YF, --月份
					--不是属期而是申报期

		- 增值税常用申报表
			- 增值税一般纳税人适用申报表

					SELECT * FROM HX_SB.SB_ZZS_YBNSR
					--销售额，1578行（一）（二）（三）（四）1列3列
					--应纳税额取24应纳税额合计

			- 增值税一般纳税人附表

					SELECT * FROM HX_SB.SB_ZZS_YBNSR_FB*;

				- 增值税一般纳税人适用申报表附列资料一（本期销售情况明细）

						SELECT * FROM HX_SB.SB_ZZS_YBNSR_FB1_BQXSQKMX;

				- 增值税一般纳税人适用申报表附列资料二（本期进项税额明细）

						SELECT * FROM HX_SB.SB_ZZS_YBNSR_FB2_BQJXSEMX;

			- 增值税纳税申报表（小规模纳税人适用）–查账征收

					SELECT * FROM HX_SB.SB_ZZS_XGM;

			- 增值税小规模附表

					SELECT * FROM HX_SB.SB_ZZS_XGM_FB_*;

			- 批扣清册

					SELECT * FROM HX_SB.SB_PKQC;

		- 所得税常用申报表
			- 中华人民共和国企业所得税年度纳税申报表

					SELECT * FROM HX_SB.SB_SDS_JMCZ_14ND_QYSDSNDNSSBZB;

			- 所得减免明细表

					HX_SB.SB_SDS_JMCZ_14ND_SDJMYHMXB;

			- 居民企业（查账征收）企业所得税月（季）度申报

					SELECT * FROM HX_SB.SB_SDS_JMCZ_YJD;

			- 居民企业所得税查账征收月季度申报减免所得税额明细表

					SELECT * FROM HX_SB.SB_SDS_JMCZ_YJD_JMSDSEMXB;

			- 居民企业（核定征收）企业所得税月（季）度及年度纳税申报

					SELECT * FROM HX_SB.SB_SDS_JMHD_YJND;

			- 财务报表类

					SELECT * FROM HX_SB.SB_CWBB_*;

			- 非居民据实申报

					SELECT * FROM HX_SB.SB_FJMJSSB_15ND_*;

			- 关联企业报告表

					SELECT * FROM HX_SB.SB_FJMJSSB_15ND_*;

			- 企业所得税扣缴报告表

					SELECT * FROM HX_SB.SB_KJ_QYSDS;

		- 消费税常用申报表
			- 消费税纳税申报表

					SELECT * FROM HX_SB.SB_XFS;
					SELECT * FROM HX_SB.SB_XFS_ZB;
					

			- 消费税纳税申报表_子表

					SELECT * FROM HX_SB.SB_XFS_ZB;

			- 消费税附表

					SELECT * FROM HX_SB.SB_XFS_FB*;

		- 车购税税常用申报表
			- 车购税车辆档案信息

					SELECT * FROM HX_SB.SB_CGS_CLDAXX;

			- 车辆购置税纳税申报表

					SELECT * FROM HX_SB.SB_CGS_SBBXBLSB;

			- 车辆购置税完税证明

					SELECT * FROM HX_SB.SB_CGS_CLGZSWSZM;

		- 财务类常用申报表
			- 资料报送采集表

					SELECT * FROM HX_SB.SB_ZLBSCJB;
					--注意该表的ZFBZ_1只有Y和NULL

			- 利润表（适用执行小企业会计制度的企业）

					SELECT * FROM HX_SB.SB_CWBB_XQYKJZZ_LRB;

			- 现金流量表（适用执行小企业会计制度的企业）

					SELECT * FROM HX_SB.SB_CWBB_XQYKJZZ_XJLLB;

			- 资产负债表（适用执行小企业会计制度的企业）

					SELECT * FROM HX_SB.SB_CWBB_XQYKJZZ_ZCFZB;

	- 四、征收
		- 常用数据表
			- 纳税人应缴税费
			- 完税证
				- HX_ZS.ZS_WSZ
			- 税收缴款书
				- 表名：HX_ZS.ZS_JKS
				- 关键字段

						ZSXM_DM,--征收项目代码
						SBFS_DM,--申报方式代码
						SKZL_DM,--税款种类代码
						SKSX_DM,--税款属性代码
						JSYJ, --计税依据
						SJJE, --实缴金额

				- 通用条件

						WHERE RKRQ >= TO_DATE(‘2016-01-01’, ‘YYYY-MM-DD’) 
						AND RKRQ < TO_DATE(‘2017-01-01’, ‘YYYY-MM-DD’) 
						--AND SKSX_DM <> ‘0601‘ --剔除海关代征 
						AND TZLX_DM IN (’1’, ‘4’), --调账类型代码

			- 应抵退信息表
			- 收入退还书
				- 表名： HX_ZS.ZS_SRTHS
				- 关键字段

						SE, --税额

				- 通用条件

						WHERE THRQ_1 >= TO_DATE(‘2016-01-01’, ‘YYYY-MM-DD’) 
						AND THRQ_1 < TO_DATE(‘2017-01-01’, ‘YYYY-MM-DD’) 
						--AND TTSJLX_DM <> ‘01‘ --剔除出口退税 
						AND TZLX_DM IN (’1’, ‘4’); --调账类型代码

			- 定期定额核定结果表
		- 常用语句
			- 查询单户或者固定名单（净入库）

					select sum(se) se 
					from (
						select sjje(ybtse) se 
							from hx_zs.zs_jks(hx_zs.zs_yjsf) 
							where tzlx_dm in ('1', '4') --未被调账;调账后产生的新税款 
								and rkrq >= 
								and rkrq <= 
						union all 
						select -se 
							from hx_zs.ZS_SRTHS --收入退还书 
							where tzlx_dm in ('1', '4') 
							and ttsjlx_dm <> '01' --剔除出口退税 
							and thrq_1 >= 
							and thrq_1 <=
					)

			- 查询全局（全口径入库）

					select sum(a.sjje) qbsr 
						from HX_zs.zs_jks a, 
						HX_ZS.ZS_WSZ wsz 
						where WSZ.TZLX_DM IN (1, 4) --未被调账;调账后产生的新税款
						AND WSZ.DJXH = b.DJXH 
						AND WSZ.HZSPUUID = a.SPUUID --汇总税票UUID, 税票UUID
						AND a.TZLX_DM IN (1, 4) 
						AND a.HZJKSBZ = 'Y' 	--汇总缴款书标志
						and a.rkrq between trunc(rq, 'yyyy') 
						and trunc(rq - 1, 'dd') 
						and a.sksx_dm <> '0601'
					union all
					select sum(a.sjje) qbsr --实缴金额
						from HX_zs.zs_jks a 
						where a.tzlx_dm in ('1', '4') 
						and a.HZJKSBZ = 'N' --汇总缴款书标志
						and a.rkrq between trunc(rq, 'yyyy') 
							and trunc(rq - 1, 'dd') 
						and a.sksx_dm <> '0601'
					union all
					select -sum(a.se) qbsr 
						from hx_ZS.ZS_SRTHS a 
						where a.thrq_1 between trunc(rq, 'yyyy') 
							and trunc(rq - 1, 'dd') 
						and a.tzlx_dm in ('1', '4') 
						and a.ttsjlx_dm <> '01'
					union all
					select sum(a.mdtkse) qbsr 
						from HX_zs.zs_mdtkmxb a 
						where a.tzlx_dm in ('1', '4') 
						and a.yskm_dm in ('101010151', '101010461') 
						and a.xhrq_1 between trunc(rq, 'yyyy') 
							and trunc(rq - 1, 'dd')

		- 免抵调库明细表
			- 表名： HX_ZS.ZS_MDTKMXB
			- 关键字段

					MDTKSE, --免抵调库税额

			- 通用条件

					WHERE GZRQ_1 >= TO_DATE(‘2016-01-01’, ‘YYYY-MM-DD’) 
					AND GZRQ_1 < TO_DATE(‘2017-01-01’, ‘YYYY-MM-DD’) 
					AND TZLX_DM IN (‘1’, ‘4’) --调账类型代码

		- 入库税额的口径
			- 一、实际入库

					HX_ZS.ZS_JKS 的 SJJE --税收缴款书.实缴金额

			- 二、净入库

					HX_ZS.ZS_JKS.SJJE-HX_ZS.ZS_SRTHS.SE 
					--税收缴款书.实缴金额-收入退还书.税额

			- 三、全口径入库

					HX_ZS.ZS_JKS.SJJE-HX_ZS.ZS_SRTHS.SE+HX_ZS.ZS_MDTKMXB.MDTKSE
					--税收缴款书.实缴金额-收入退还书.税额+免抵调库税额

	- 五、发票
		- 发票领用表

				SELECT * FROM HX_FP.FP_LY;--购票人信息

		- 发票领用明细表

				SELECT * FROM HX_FP.FP_LY_MX;--领用的发票信息

		- 发票代开
			- 发票开具信息

					SELECT A.DKSQUUID, --代开申请UUID
					A.FPZL_DM, 	--发票种类代码
					A.FP_DM, 	--发票代码
					A.FPHM, 	--发票号码
					A.KPJE, 	--开票金额
					A.KJRQ 		--开具日期
					FROM HX_FP.FP_DK_FPKJXX A;

			- 发票代开税费明细

					SELECT B.DKSQUUID, --代开申请UUID
					B.ZSXM_DM, --征收项目代码
					B.ZSPM_DM, --征收品目代码
					B.SRZE, --收入总额
					B.YNSFE, --应纳税费额
					B.YBSFE --应补税费额
					FROM HX_FP.FP_DK_SFMX B;--发票代开税费明细

			- 专票代开信息

					SELECT * FROM HX_FP.FP_DK_ZZSFP;
					SELECT * FROM HX_FP.FP_DK_ZZSFP_HLMX;

			- 普票代开信息

					SELECT * FROM HX_FP.FP_DK_ZZSPTFP;
					SELECT * FROM HX_FP.FP_DK_ZZSPTFP_HLMX;

	- 六、优惠
		- 常用数据表
			- 减免税审批结果
				- 表名：HX_YH.YH_JMSSPJG
				- 关键字段

						JMXMDL_DM, --减免项目大类代码
						JMXMXL_DM, --减免项目小类代码
						JMSSPSX_DM, --减免税审批事项代码
						SSJMXZHZ_DM, --减免性质汇总代码
						JMFS_DM, --减免方式代码
						JMQXQ, --减免期限起
						SJJZRQ, --数据截止日期

				- 相关代码表相关代码表

						SELECT * FROM HX_DM_QG.DM_GY_SWSX;
						SELECT * FROM HX_DM_QG.DM_GY_SSJMXZ;
						SELECT * FROM HX_DM_QG.DM_YH_JMFS;
						SELECT * FROM HX_DM_QG.DM_YH_JMXMXL;

			- 征前减免
				- 表名：HX_SB.SB_ZQJM
				- 征前减免与减免税审批结果、申报信息的关联

						SELECT A.JMFS_DM,C.DJXH,C.SBXXUUID,C.SE,D.JMSE
						FROM HX_YH.YH_JMSSPJG A, --减免税审批结果
						HX_SB.SB_ZQJMFB B, --征前减免附表
						HX_SB.SB_ZQJM C,
						HX_SB.SB_SBXX D
						WHERE A.YHPZUUID = B.JMSPUUID --优惠凭证UUID,减免审批UUID
						AND B.JMUUID = C.JMUUID
						AND NVL(B.ZFBZ_1, 'N') = 'N'
						AND NVL(A.YXBZ, 'Y') = 'Y'	--有效标志
						AND NVL(A.ZFBZ_1, 'N') = 'N'
						AND C.SBXXUUID = D.SBXXUUID;

			- 应抵退信息表
				- 表名：HX_ZS.ZS_YDTXX
				- 应抵退信息表与减免税审批结果、收入退还书的关联

						SELECT A.JMFS_DM,B.SE,D.DJXH,D.SE
						FROM HX_YH.YH_JMSSPJG A,
						HX_ZS.ZS_YDTXX B,
						HX_ZS.ZS_SRTHS D
						WHERE A.YHPZUUID = B.YHPZUUID
						AND B.YDTUUID = D.YDTUUID
						AND NVL(A.ZFBZ_1,'N') ='N'
						AND NVL(A.YXBZ,'Y')='Y'	--有效标志

			- 减免税申请审
				- 审批表表名：HX_YH.YH_JMSSQSPB
				- 审批明细表表名：HX_YH.YH_JMSSQSPB_MX
			- 增值税减免税
				- 免税项目表名：SB_ZZS_FB_ZZSJMSSBMXB_MSXM
				- 减税项目表名：SB_ZZS_FB_ZZSJMSSBMXB_JSXM
			- 所得税优惠
				- 新优惠明细表表名：SB_SDS_JMCZ_14ND_JMSDSYHMX
				- 旧优惠明细表表名：SB_SDS_JMCZ_ND_FB5_SSYH
		- 常用语句
			- 有税收优惠审批

					select nsr.nsrmc, 
						nsr.nsrsbh, 
						jg.jmsspsx_dm, 	--减免税审批事项代码
						dm.swsxmc 			--税务事项名称
					from GZ_HX_DJ.DJ_NSRXX nsr, 
						gz_hx_yh.yh_jmsspjg jg, --减免税审批结果 
						hx_dm_qg.dm_gy_swsx dm 		--税务事项代码
					where nsr.djxh = jg.djxh 
						and jg.jmsspsx_dm = dm.swsx_dm	--减免审批事项代码,税务事项代码 
						and jg.zfbz_1 <> 'Y' 
						and jg.yxbz = 'Y' 
						and jg.qxbz = 'N' --取消标志
						and jg.jmqxq >= 	--减免期限起
						and jg.jmqxz <=

			- 《增值税减免税申报明细表》是否存在“固定资产备案”或“购买税控设备”代码

					select nsr.nsrmc, 
						nsr.nsrsbh, 
					case 
						when exists (select 1 
								from GZ_HX_SB.SB_ZZS_FB_ZZSJMSSBMXB_MSXM 
										--增值税减免税申报明细表-免税项目
								where hmc in ('0001129924', '0001129914', '0001129917') 	
									and sbuuid = sbb.sbuuid
						) or exists (select 1 
								from GZ_HX_SB.SB_ZZS_FB_ZZSJMSSBMXB_JSXM 
								where hmc in ('0001129924', '0001129914', '0001129917') 
									and sbuuid = sbb.sbuuid
						) then '是' else '否' 
					end
					gdzcskbz 
					from GZ_HX_DJ.DJ_NSRXX nsr, 
						GZ_HX_SB.SB_SBB sbb 
					where nsr.djxh = sbb.djxh 
						and sbb.SKSSQZ >= date '2017-04-01' 
						and sbb.SKSSQZ <= date '2017-06-30' 
						and sbb.zfbz_1 = 'N' 
						and sbb.gzlx_dm_1 in ('1', '5') --更正类型代码

			- 查询高新企业减免

					select d.nsrsbh, 
						d.nsrmc, 
						e.swjgmc, 
						b.ynssde, 	--应纳税所得额
						b.jmsdse, 	--减、免所得税额
						c.gjzdfcgxjsqy --国家需要重点扶持的高新技术企业
					from hx_sb.sb_sbb 											a, 
						hx_sb.sb_sds_jmcz_14nd_qysdsndnssbzb 	b, --所得税年度申报表
						hx_sb.sb_sds_jmcz_14nd_jmsdsyhmx 			c, --减免所得税优惠明细 
						hx_dj.dj_nsrxx 	d, 
						hx_dm_zdy.dm_gy_swjg 	e --税务机构代码
					where a.sbuuid = b.sbuuid 
						and a.sbuuid = c.sbuuid 
						and a.djxh = d.djxh 
						and d.zgswskfj_dm = e.swjg_dm 
						and a.zfbz_1 = 'N' 
						and a.gzlx_dm_1 in ('1', '5') 
						and a.skssqq = date '2014-01-01' 
						and a.skssqz = date '2014-12-31' 
						and c.gjzdfcgxjsqy > 0

	- 七、法制
		- 税收（规费）违法行为登记：HX_FZ.FZ_SSWFXWDJ
		- 税务行政处罚决定书：HX_FZ.FZ_SWXZCFJDS
		- 税务行政处罚决定书（简易）：HX_FZ.FZ_SWXZCFJDS_JY
		- 税收违法行为行政处罚审查报告（非稽查处罚）：HX_FZ. FZ_SSWFXWXZCFSCBG
		- 税务行政处罚情况表（稽查处罚）：HX_FZ.FZ_SWXZCFQKB_JCCF
	- 八、法制、稽查
		- 常用数据表
			- hx_fz.fz_sswfxwdj 税收（规费）违法行为登记

				主要字段

				[](https://s3-us-west-2.amazonaws.com/notion-static/4782dc81995a45479de115c48cfb953c/Untitled)

				作废的话，作废日期不会为空

			- hx_fz.fz_swxzcfjds 税务行政处罚决定书
			主要字段

				[](https://s3-us-west-2.amazonaws.com/notion-static/b34a9bcb89704c2c8465716f4edbed84/Untitled)

		- 稽查案件信息
			- 表名：HX_JC.JC_AJXX 稽查案件信息
	- 工作流、综合
		- 工作流
			- （一）流程名词介绍
				- 1.process流程
				- 2.activity活动，流程中的各个环节
				- 3.workitem工作项，即待办
				- 4.mh 门户，金三集成门户
				- 5.lcslid 流程实例ID，流程实例化后
				- 6.lcswsx_dm 流程相关联的税务事项
				- 7.spls 审批历史
				- 8.flcrw 非流程任务

					报验登记纳税人建筑业项目登记、备案最低计税价格、备案最低计税价格(终审不通过)、变更税务登记、车辆购置税申报、大要案情况报告表、发票柜台调拨出库、发票柜台调拨申请、发票库房调拨出库、发票库房调拨申请、更正调库、管户分配、核定计税价格、核定计税价格(终审不通过)、稽查案件审理、稽查案源登记、检举管理、涉税事项内部移送反馈、涉税事项内部移送反馈单、税（费）种认定、税收减免备案、税务事项通知书、外埠纳税人申报查验货物、证件增补发

				- 9.XGSJ 相关数据—个性化的数据
			- （二）表介绍
				- 1.流程
					- HX_GZLYQ.WR_PROCESS—流程主表
					- HX_GZL.GZL_YX_PROCESS—运行流程实例扩展表
					- HX_GZLYQ.WR_MHPROCESS—门户流程
				- 2.待办
					- HX_GZLYQ.WR_WORKITEM—工作项
					- HX_GZL.GZL_YX_WORKITEM—工作项扩展表，具体到某税务机关某岗位的待办
					- HX_GZLYQ.WR_MHWORKITEM—门户工作项，具体到虚拟待办人
				- 3.活动
					- HX_GZLYQ.WR_ACTIVITY—记录环节的前后关系
				- 4.审批历史
					- HX_GZL.GZL_SL_SPLS—审批历史
					- HX_GZL.GZL_SLLS_SPLS —结存
				- 5.非流程
					- HX_GZL.GZL_YX_FLCRWZB—工作流非流程任务主表
					- HX_GZL.GZL_YX_FLCRWMX—非流程任务代办人员表
				- 6.流程相关数据
					- HX_GZL. GZL_YX_XGSJ — 用流程实例id关联LCSLID
			- （三）表间关系

					select * from hx_gzlyq.wr_process wp 
					left join hx_gzl.gzl_yx_process gp on wp.id = gp.processinstanceid 
					left join hx_gzlyq.wr_mhprocess wmp on wmp.PROCINSTID = wp.id
					--查待办 
					left join hx_gzlyq.wr_workitem ww on ww.PROCINSTID = wp.id left join hx_gzl.gzl_yx_workitem gw on gw.workitemid = ww.id left join hx_gzlyq.wr_mhworkitem wmw on wmw.gzxid = to_char(ww.id)
					--查流转 
					left join hx_gzlyq.wr_activity wa on wa.procinstid = wp.id ----查对应的前一环节 
					left outer join hx_gzlyq.wr_activity previous_wa on previous_wa.id = wa.fromnodes 
					--审批历史 
					left join HX_GZL.GZL_SL_SPLS gs on gs.workitemid = ww.id 
					----审批历史_结存 
					left outer join HX_GZL.GZL_SLLS_SPLS gss on gss.workitemid = ww.id

			- （四）相关SQL
				- 1.查待办
					- 用lcslid和djxh
						- 根据业务数据的lcslid查到对应的流程信息
						- 同一个lcslid对应多条记录时，用纳税人的djxh进一步筛选（e.g 批量核定）
					- 用相关数据里的nsrsbh等
						- 直接使用nsrsbh在相关数据表中查找流程
					- 用发起人WR_MHWORKITEM.RWFQR
					- 用待办人的WR_MHWORKITEM.XNDBRDM in (swjg_dm||'#'||gw_dm, swjg_dm)
				- 2.查稽查业务审批过程数据

						SELECT 
							JYS.WSBH, 
							JYS.JSSWJG_DM, 
							TO_CHAR(JYS.ZGJY) ZGJY, 
							JYS.WSZZRQ, 
							(CASE WHEN SP.SPZT = '2' 
								THEN DECODE(SP.SPJG,'1','同意','不同意') 
							END) ZSTYBZ, 
							(CASE WHEN SP.SPZT = '2' THEN SP.SPSJ END) ZSRQ_3 
						FROM HX_JC. JC_ZGJYS JYS, 
							HX_JC.JC_AJXX AJ, 
							HX_GZL.GZL_SLLS_SPLS SP 
						WHERE JYS.JCAJXXUUID = AJ.JCAJXXUUID 
							AND JYS.LCSLID = SP.LCSLID(+) 

		- 综合
			- （一）简介

			- （二）表介绍
			- （三）相关SQL
				- 核定定额执行期满定期定额户清册

						SELECT * 
						FROM ZS_HD_DQDEHD_JG DEJG, 
							ZH_TZSXX TZSXX, 
							DJ_NSRXX NSRXX 
						WHERE DEJG.DJXH = NSRXX.DJXH 
							AND DEJG.LCSLID = TZSXX.LCSLID(+)

				- 涉税事项内部移送明细清册

						SELECT * 
						FROM ZH_SSSXNBYSJFKB FKB, 
							DJ_NSRXX NSR, 
							ZH_SHJCYJQD QD 
						WHERE FKB.DJXH = NSR.DJXH(+) 
							AND FKB.SSSXNBYSJFKBUUID = QD.SSSXNBYSJFKBUUID(+);

			- （四）表间关系
				- 1.相关业务与文书主表关联的方法
					- 申请不认定一般纳税人
						- LCSLID和DJXH
					- 税务认定资格取消
						- LCSLID和DJXH
					- 一般纳税人认定信息清册
						- LCSLID和DJXH
					- 税收优惠
						- LCSLID和DJXH
					- 稽查类
						- GY_WS_WSZB.ywzjuuid = jc_ayxx.jcajxxuuid
						- GY_WS_WSZB.ywzjuuid = jc_ajxx.jcajxxuuid
					- 简并征期
						- GY_WS_WSZB.YWWSUUID = RD_JBZQRDJGB.uuid
					- 一般纳税人辅导期管理信息
						- GY_WS_WSZB.YWWSUUID = RD_YBNSRFDQGLSQB.YWPZUUID
				- 2.文书无纸化、电子文书对应的数据

					文书主表GY_WS_WSZB的xml流水号XMLLSH字段，在原始凭证数据表hx_yspz.yspz_xmlsjb_new中查

					[](https://s3-us-west-2.amazonaws.com/notion-static/a812b6f1c15b40b998943e9e1120edf2/Untitled)

- 防伪税控系统
	- 一、档案信息 (纳税人信息)
		- 一般纳税人档案表：
			- HTJS.HT_YBNSR_DAB
			- 关键字段

				YXBZ为’N’的才是有效的纳税人

		- 发行企业信息
			- HTJS.FX_QY_NSRXX
			- 关键字段
				- FX_ZT ：‘1’的才是防伪税控里面注册登记的纳税人
				- NSR_XZ：1为一般纳税人，8为小规模纳税人
	- 二、存根联
		- 专票存根联信息

				SELECT * FROM HTJS.CB_FPCGL_MX;

		- 专票存根联货物清单

				SELECT * FROM HTJS.CB_FPCGL_MX_QD;
				SELECT * FROM HTJS.CB_FPCGL_MX_QDMX;

		- 普票存根联信息

				SELECT * FROM HTJS.CB_FDKFPCGL_MX;

		- 普票存根联明细

				SELECT * FROM HTJS.CB_FDKFPCGL_MX_QD;
				SELECT * FROM HTJS.CB_FDKFPCGL_MX_QDMX;

	- 三、抵扣联
		- 专票抵扣联信息

				SELECT * FROM HTJS.RZ_FPDKL_MX;

		- 专票抵扣联货物清单

				SELECT * FROM HTJS.RZ_FPDKL_MX_QD;

- 电子底账系统
	- 一、档案信息(纳税人信息)
		- 一般纳税人档案表（航信）
			- DZDZ_DA_YBNSR_HX
				- XYJB：纳税人信用等级；
				- QYBZ：是否启用勾选确认
	- 二、勾选确认
		- 电子抵账的勾选确认条件

				SELECT * FROM DZDZ.DZDZ_FPXX_YDK A
				WHERE RZZT_DM = '0'
				AND QRZT_DM = '1'
				AND KPRQ >= TO_DATE('2017-02-01', 'YYYY-MM-DD')
				AND KPRQ < TO_DATE('2017-03-01', 'YYYY-MM-DD')
				--2016年10月后电子底账的勾选确认条件才确定下来

		- 防伪税控勾选确认判断

				SELECT * FROM HTJS.RZ_FPDKL_MX A
				WHERE A.RZ_FS = '6'
				AND A.RZ_SJ >= TO_DATE('2017-02-01', 'YYYY-MM-DD')
				AND A.RZ_SJ < TO_DATE('2017-03-01', 'YYYY-MM-DD')

	- 三、发票信息
		- 专票

				SELECT * FROM DZDZ.DZDZ_FPXX_ZZSFP;
				SELECT * FROM DZDZ.DZDZ_HWXX_ZZSFP;

		- 普票

				SELECT * FROM DZDZ.DZDZ_FPXX_PTFP;
				SELECT * FROM DZDZ.DZDZ_HWXX_PTFP;

		- 货运专票

				SELECT * FROM DZDZ.DZDZ_FPXX_HYZP;
				SELECT * FROM DZDZ.DZDZ_HWXX_HYZP;

		- 机动车发票

				SELECT* FROM DZDZ.DZDZ_FPXX_JDCFP;

- 出口退税系统
	- 出口退税介绍
		- 1、定义：出口产品退（免）税，即对出口货物退还其在国内生产和流通环节实际缴纳的增值税、消费税。
		- 2、分类：生产企业：实行免、抵、退税方法外贸企业：实行免、退税方法
	- 数据字典

			SELECT * FROM TSSH.T_DICT;

	- 出口企业信息

			SELECT * FROM TSSH.CPCODE;

	- 免抵退申报明细表（未结束流程）

			SELECT * FROM TSSH.GC_SB_TSSB_SC;

	- 免抵退申报明细表（已结束流程）

			SELECT * FROM TSSH.GC_TSSB_SC;

	- 免抵退汇总表

			SELECT * FROM TSSH.GC_MDTSB;

	- 外贸企业出口明细表

			SELECT * FROM TSSH.GC_MTS_TSSB;

	- 生产企业出口明细表

			SELECT * FROM TSSH.GC_TSSB_SC;

- 营改增税负分析平台
	- 一、决策一包
		- 中间表
			- J1_YGZ.YGZFX_ZJB开头的所有表
		- 结果表
			- J1_YGZ.YGZFX_FXB开头的所有表
	- 二、核心征管
		- 营改增税负分析信息登记表

				SELECT * FROM HX_DJ.DJ_YGZSFFXXXDJB;

		- 营改增税负分析测算明细表

				SELECT * FROM HX_SB.SB_ZZS_YBNSR_FB_YGZSFFXCSM;

		- 营改增主行业代码

				SELECT * FROM HX_DM_QG.DM_GY_YGZZHY;

- 其他系统
	- 电子发票

			SELECT * FROM DZFP.JS_SKSKJDK_DZFPMX;

	- 货运系统

			SELECT * FROM SKSKJ.JS_SKSKJDK_JDCFPMX;--机动车发票
			SELECT * FROM SKSKJ.JS_SKSKJDK_HYZZSFPMX;--货运发票

	- 稽核系统

			SELECT * FROM HGWSPZ.HGWS1；--海关票信息

	- 外部信息交换系统
		- WBJH.WBJH_CJ_SJ 开头的所有表