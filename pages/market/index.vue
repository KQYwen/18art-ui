<template>
	<view class="page">
		<u-sticky h5-nav-height="0">
			<view class="top-box">
				<view class="" style="position: relative;">
					<input type="text" class="search" v-model="keyword" @confirm="getlist('search')"
						placeholder="请输入关键词搜索" placeholder-class="placesty">
					<view class="left_img">
						<image src="/static/search.png" mode=""></image>
					</view>
				</view>
				<view class="box">
					<view class="box_left">
						<view class="" v-for="(item,index) in classlist" @click="getone_class(index)"
							:class="classlist_act==index?'classlists1':'classlists'">{{item}}</view>
					</view>
					<!-- <view class="classlists" style="margin-right:0;" @click="change(2)">筛选</view> -->

					<!-- <view class="top">
						<view class="flex align-center" v-for="(item,index) in navTab" :key="index"
							:class="active==index?'hei':'hui'" @click="active = index;change(index)">
							{{item.name}}
						</view>
					</view>
					<view class="class_tab" v-if="one_show">
						<view class="" v-for="(item,index) in classlist" @click="getone_class(index)"
							:class="classlist_act==index?'classlists1':'classlists'">{{item}}</view>
					</view>
					<view class="class_tab" v-if="two_show">
						<view class="" v-for="(item,index) in classlist2" @click="gettwo_class(index)"
							:class="classlist_act2==index?'classlists1':'classlists'">{{item}}</view>
					</view> -->
				</view>
			</view>
			<u-tabs :list="list2" :current="current" @change="change2" v-if="index==0"></u-tabs>
		</u-sticky>

		<view>
			<scroll-view :scroll-y="true" id="box" @scrolltolower="getlist('up')">
				<view class="flex align-center flex-wrap justify-between padding scroo-box" v-if="index == 0">
					<view class="bg-white radius20 margin-bottom-sm lists_box"
						@click="util.urlTo('index_detail?type=0&id='+item.goods_id)" v-for="(item,index) in list"
						:key="index">
						<image :src="item.goods.goods_image" class="min_img" mode="aspectFill"></image>
						<view class="text">
							<view class="name">{{item.goods.goods_name}}</view>
							<!-- <view class="flex align-center flex-sub margin-top-xs">
								<image :src="item.goods.publish_image"
									style="width: 38rpx;height: 38rpx;border-radius: 50%;" mode="">
								</image>
								<view class="padding-left-sm font24 col-999 text-1" style="width: 120rpx;">
									{{item.goods.publisher}}
								</view>
							</view> -->
							<view class="flex align-center" style="font-size: 20rpx;">
								<view class="left flex justify-center align-center">
									限量
								</view>
								<view class="right flex justify-center align-center  ">
									{{item.goods.limit_number}}
								</view>
							</view>
							<view class="price">￥<text class="big">{{item.goods_price}}</text>起</view>
							
						</view>
					</view>
				</view>
				<view class="flex align-center flex-wrap justify-between padding scroo-box" v-else>
					<view class="bg-white radius20 margin-bottom-sm lists_box"
						@click="util.urlTo('index_detail?type=1&id='+item.box_id)" v-for="(item,index) in list"
						:key="index">
						<image :src="item.box.box_image" style="" class="min_img" mode="aspectFill"></image>
						<view class="text">
							<view class="name">{{item.box.box_name}}</view>
							<!-- <view class="flex align-center flex-sub margin-top-xs">
								<image :src="item.box.publish_image"
									style="width: 38rpx;height: 38rpx;border-radius: 50%;" mode="">
								</image>
								<view class="padding-left-sm font24 col-999 text-1" style="width: 120rpx;">
									{{item.box.publisher}}
								</view>
							</view> -->
							
							<view class="flex align-center" style="font-size: 20rpx;">
								<view class="left flex justify-center align-center">
									限量
								</view>
								<view class="right flex justify-center align-center  ">
									{{item.box.limit_number}}
								</view>
							</view>
							
							<view class="price">￥<text class="big">{{item.box_price}}</text>起</view>
						</view>
					</view>
				</view>
			</scroll-view>
		</view>
		<view class=""
			style="background-color:rgba(0,0,0,0.5);position: fixed;right: 0;bottom: 0px;height:100%;width:100%;"
			v-show="modal">
			<view class="w-all " style="position: fixed;right: 0;bottom: 0px;z-index: 99999;
		background-color: #fff;padding:20rpx;" v-show="modal" :style="{height:boxHeight+'px'}">
				<view class="text-lg mar28">
					专辑
				</view>
				<view class="flex flex-wrap " style="padding:  18upx;">
					<view v-for="(item,i) in classion " :key="i" style="" class="padding-xs">
						<button class="cu-btn radius14 w-all text-black"
							:class="classionIndex==i?'bg-blue text-white':'bgblack'"
							@click="classionIndex=i;getgoodsTag()">{{item.title}}</button>
					</view>
				</view>
				<view class="text-lg mar28" v-show="classionIndex!=-1">
					{{classlist[index]}}
				</view>
				<view class="text999 text-center mar28" v-if="!goodsTag.length&&classionIndex!=-1">
					暂无此类{{classlist[index].name}}
				</view>
				<view class="flex flex-wrap " style="padding: 0 18upx;" v-if="index==0">
					<view v-for="(item,i) in goodsTag" :key="i" style="" class="padding-xs">
						<button class="cu-btn radius14 w-all text-black"
							:class="goodsTagIndex==i?'bg-blue text-white':'bgblack'"
							@click="goodsTagIndex=i;goods_id=item.id;getlist('search');modal=false">{{item.goods_name}}</button>
					</view>
				</view>
				<view class="flex flex-wrap " style="padding: 0 18upx;" v-else>
					<view v-for="(item,i) in goodsTag" :key="i" style="" class="padding-xs">
						<button class="cu-btn radius14 w-all text-black"
							:class="goodsTagIndex==i?'bg-blue text-white':'bgblack'"
							@click="goodsTagIndex=i;goods_id=item.id;getlist('search');modal=false">{{item.box_name}}</button>
					</view>
				</view>
				<view class="margin-xl text-center">
					<button class="cu-btn radius14 lg bgcyan" @click="modal=false">关闭</button>
				</view>
			</view>
		</view>

		<u-popup v-model="three_show" mode="right" width="550">
			<view class="right_float">
				<view class="top" style="margin-top: 30rpx;">
					<view class="title u-flex">
						<image src="/static/fenlei.png" mode=""></image>
						主题分类
					</view>
					<view class="u-flex u-margin-top-30" style="flex-wrap: wrap;">
						<view class="top_box" :class="classionIndex==index?'top_box top_box2':'top_box'"
							v-for="(item,index) in classion" :key="index" @click="classionIndex=index;getgoodsTag()">
							{{item.title}}
						</view>
					</view>
				</view>

				<view class="bot" style="margin-top: 30rpx;">
					<view class="title u-flex">
						<image src="/static/fenlei.png" mode=""></image>
						二级分类
					</view>
					<view class="u-flex  u-margin-top-30" style="flex-wrap: wrap;">
						<view class="top_box" :class="goodsTagIndex==index?'top_box top_box2':'top_box'"
							v-for="(item,index) in goodsTag" :key="index"
							@click="goodsTagIndex=index;goods_id=item.id;">
							{{classlist_act==0?item.goods_name:item.box_name}}
						</view>
					</view>
				</view>

				<view class="bot_btns u-flex u-row-around  u-margin-top-30">
					<view class="bot_btn_hui"
						@click="goods_id='';classionIndex= -1;goodsTagIndex=-1;getlist('search');three_show=false;goodsTag=''">
						重置</view>
					<view class="bot_btn" @click="getlist('search');three_show=false">确定筛选</view>
				</view>

			</view>
		</u-popup>
	</view>
</template>

<script>
	import data from './data.js'; //筛选菜单数据
	export default {
		data() {
			return {
				page: 1,
				type: 2,
				list: [],

				classlist: ['数字藏品', '盲盒'],
				classlist2: ['价格', '时间'],
				classlist_act2: 0,
				classlist_act: 0,
				classion: '',
				keyword: '',
				index: 0,
				navTab: [{
						name: '藏品'
					},
					{
						name: '排序'
					},
					{
						name: '筛选'
					}
				],

				active: 0,
				active2: 0,
				filterData: [],
				defaultSelected: [],
				goods_id: '',
				modal: false,
				classionIndex: -1,
				goodsTagIndex: -1,
				goodsTag: '',
				boxHeight: '',
				one_show: false,
				two_show: false,
				three_show: false,
				list2: [{
					id:'',
					name: '全部'
				}],
				current: 0
			}
		},

		onReachBottom() {
			console.log(123);
			this.page += 1;
			this.getlist()
		},

		onShow(e) {
			this.getType()
			this.filterData = data;

			this.page = 1;
			this.list = [];
			// console.log(getApp().globalData.paramsData)
			this.getclass();
			this.getlist()

		},
		onReady() {
			this.box();
		},
		methods: {
			change2(index) {
				this.current = index;
				this.goods_class = this.list2[index].id
				this.getlist('search')
			},
			showtost() {
				uni.showToast({
					icon: 'none',
					title: '该通道暂未开启',
				});
			},
			todeil() {
				uni.navigateTo({
					url: '/pages/my/order'
				})
			},
			box() {
				const query = uni.createSelectorQuery().in(this);
				query.select('#box').boundingClientRect(data => {
					this.boxHeight = this.windowHeight - data.top - 50;
				}).exec();
			},
			confirm(e) {
				console.log(e)
			},
			bindPickerChange(e) {
				console.log(e)
				this.active2 = e
				this.page = 1;
				this.list = [];
				this.classionIndex = -1;
				this.goodsTagIndex = -1;
				this.index = e;
				this.getlist();
			},
			async getclass() {
				this.util.request('goods/classion', {}, 'POST').then(res => {
					this.classion = res;

					// this.getlist();
				})
			},

			getgoodsTag() {
				if (this.index == 0) {
					this.util.request('goods/class_goods', {
						class: this.classion[this.classionIndex].id
					}).then(res => {
						this.goodsTag = res;
					})
				} else {
					// this.goods_id=this.classion[this.classionIndex].id;
					// this.modal=false;
					// this.getList(1);
					this.util.request('goods/class_box', {
						class: this.classion[this.classionIndex].id
					}).then(res => {
						this.goodsTag = res;
					})
				}
			},
			change(e) {
				if (e == 0) {
					// this.type = 2;
					// this.page = 1;
					// this.list = [];
					this.two_show = false
					this.goodsTag = ''
					if (this.one_show == true) {
						this.one_show = false
					} else {
						this.one_show = true
					}

					// this.getlist();
				} else if (e == 1) {
					this.one_show = false
					if (this.two_show == true) {
						this.two_show = false
					} else {
						this.two_show = true
					}
				} else if (e == 2) {
					this.two_show = false
					this.one_show = false
					this.three_show = true
				}
				//  else if (e == 2) {
				// 	this.modal = true
				// }

			},
			getone_class(i) {
				this.classlist_act = i;
				this.one_show = false
				this.index = i;
				this.navTab[0].name = this.classlist[i]
				this.page = 1;
				this.list = [];
				this.getlist();
			},
			gettwo_class(i) {
				this.classlist_act2 = i;
				this.two_show = false
				if (this.classlist_act2 == 0) {
					this.type = 2
				} else {
					this.type = 1
				}
				this.navTab[1].name = this.classlist2[i]
				this.page = 1;
				this.list = [];
				this.getlist();
			},
			getType(){
				this.util.request('goods/classion', {}).then(res => {
					res.forEach(item=>{
						item.name = item.title
					})
					this.list2 = this.list2.concat(res)
				})
			},
			getlist(e) {
				if (e == 'search') {
					this.page = 1;
					this.list = [];
				}
				if (e == 'up') {
					this.page++;
				}
				if (this.index == 0) {
					this.util.request('goods/bazaar_goods', {
						goods_id: this.goods_id,
						sort: this.type,
						keyword: this.keyword,
						page: this.page,
						goods_class:this.goods_class
					}).then(res => {
						this.list = this.list.concat(res);
					})
				} else {
					this.util.request('goods/bazaar_box', {
						id: this.goods_id,
						sort: this.type,
						keyword: this.keyword,
						page: this.page,
						// goods_class:this.goods_class
					}).then(res => {
						this.list = this.list.concat(res);

					})
				}
			}
		}
	}
</script>

<style lang="scss">
	.u-tabs{
		border-bottom: 1px solid #c0bfbf;
	}
	.right_float {
		padding: 60rpx 35rpx;
		padding-right: 0rpx;
		overflow-y: auto;
		padding-top:100rpx;

		.bot_btn_hui {
			width: 176rpx;
			height: 68rpx;
			background: #D8D8D8;
			border-radius: 10rpx;
			line-height: 68rpx;
			text-align: center;
			font-size: 28rpx;
			font-family: PingFang SC-中黑体, PingFang SC;
			font-weight: 500;
			color: #9F9F9F
		}

		.bot_btn {
			width: 198rpx;
			height: 68rpx;
			background: #3b3f47;
			border-radius: 10rpx;
			line-height: 68rpx;
			text-align: center;
			font-size: 28rpx;
			font-family: PingFang SC-中黑体, PingFang SC;
			font-weight: 500;
			color: #fff
		}

		.title {
			font-size: 28rpx;
			font-family: PingFang SC-中黑体, PingFang SC;
			font-weight: 500;
			color: #444444;

			image {
				width: 40rpx;
				height: 40rpx;
				margin-right: 10rpx;
			}
		}

		.top_box {
			padding: 15rpx 24rpx;
			background: #EEEEEE;
			border-radius: 10rpx;
			font-size: 24rpx;
			font-family: PingFang SC-常规体, PingFang SC;
			font-weight: normal;
			color: #9F9F9F;
			margin-right: 20rpx;
			margin-bottom: 20rpx;
		}

		.top_box2 {
			background-color: #3b3f47;
			color: #fff;
		}

	}

	.lists_box {
		margin-bottom: 34rpx;
		// margin-left: 30rpx;
		width: 330rpx;
		background-color: #fff;
		box-shadow: 0px 0px 60rpx 0px rgba(0, 0, 0, 0.10196078568696976);
		border-radius: 6rpx;
		position: relative;

		.min_img {
			border-radius: 6rpx;
			width: 330rpx;
			height: 330rpx;
		}

		.text {
			padding: 28rpx 0 34rpx 32rpx;
			font-size: 28rpx;
			font-family: Segoe UI-Bold, Segoe UI;
			font-weight: bold;
			color: #282828;
			
			.name{
				font-weight: 700;
				    font-size: 36rpx;
				    
				    letter-spacing: 1rpx;
				    color: #000;
			}

			.price {
				font-size: 28rpx;
				font-family: Segoe UI-Bold, Segoe UI;
				font-weight: bold;
				color: #282828;
				margin-top: 5rpx;
				text-align: right;
				padding-right:20rpx;
				
				.big{
					font-size:36rpx;
				}
			}
		}
	}

	.pay_status {
		position: absolute;
		z-index: 99;
		color: #fff;
		background-color: rgba(255, 255, 255, 0.2);
		height: 50rpx;
		line-height: 50rpx;
		width: 100%;
		text-align: center;
	}

	.page {
		background-color: #fff;
		min-height: 100vh;
	}

	.placesty {
		font-size: 24rpx;
		color: #999999;
	}

	.top-box {
		
		padding: 30rpx;
		padding-top:80rpx;
		width: 100%;
		background: linear-gradient(270.11deg, #000 -17.5%, #666 120.7%, #404040 0);

		.search {
			margin-top: 30rpx;
			height: 76rpx;
			background: #FFFFFF;
			box-shadow: 0px 12rpx 24rpx 0px rgba(103.0000014603138, 169.00000512599945, 255, 0.16078431904315948);
			border-radius: 38rpx;
			padding-left: 96rpx;
		}

		.left_img {
			position: absolute;
			left: 24rpx;
			top: 24rpx;
			height: 30rpx;
			padding-right: 20rpx;
			border-right: 1rpx solid #8F8F8F;

			image {
				width: 30rpx;
				height: 30rpx;
			}
		}
	}

	.left {
		display: inline-block;
		margin-top: 23rpx;
		padding: 0 8rpx;
		height: 36rpx;
		font-style: normal;
		font-weight: 700;
		font-size: 24rpx;
		line-height: 36rpx;
		color: #441c02;
		background: linear-gradient(23.86deg, #ffccb8 -15.3%, #ffc582 96.5%);
	}
	
	.right {
		display: inline-block;
		margin-top: 23rpx;
		padding: 0 8rpx;
		height: 36rpx;
		font-style: normal;
		font-weight: 700;
		font-size: 24rpx;
		line-height: 36rpx;
		color: #b47528;
		background: rgba(240, 213, 182, .24);
	}

	.bttom_box {
		width: 336rpx;
		padding: 30rpx 26rpx;
		background: #FFFFFF;
		box-shadow: 0px 0px 20rpx 0px rgba(0, 0, 0, 0.10196078568696976);
		border-radius: 28rpx;
		position: absolute;
		left: -6rpx;
		top: 294rpx;

		.title {
			font-size: 28rpx;
			font-family: Segoe UI-Bold, Segoe UI;
			font-weight: bold;
			color: #282828;
		}





		.way {
			padding: 5rpx 10rpx;
			border: 1rpx solid #BBBBBB;
			border-radius: 50rpx;


			text-align: center;
			font-size: 18rpx;
			font-family: Source Han Sans CN-Regular, Source Han Sans CN;
			font-weight: 400;
			color: #BBBBBB;
		}
	}

	.box {
		// background: #FFFFFF;
		border-radius: 46rpx;
		padding: 52rpx 0rpx;
		padding-bottom: 20rpx;
		// margin:52rpx 0;
		position: relative;
		display: flex;
		align-items: center;
		justify-content: space-between;

		.class_tab {
			width: 100%;
			padding: 0rpx 92rpx 24rpx 92rpx;
			position: absolute;
			left: 0;
			bottom: -200 rpx;
			background-color: #F1F1F1;
			z-index: 999999999;
		}


		.top {
			padding: 0 100rpx;
			display: flex;
			align-items: center;
			justify-content: space-around;
			font-size: 28rpx;

			.hui {
				color: #A5A5A5
			}

			.hei {
				font-weight: 900;
				color: #F44D42;

			}
		}
		
		.box_left{
			display: flex;
			align-items: center;
		}



		.classlists1 {
			
			white-space: nowrap;
			font-style: normal;
			font-weight: bold;
			font-size: 40rpx;
			line-height: 42rpx;
			color:#fff;
			text-align: center;
			margin-right:60rpx;
		}

		.classlists {
			white-space: nowrap;
			font-style: normal;
			font-weight: bold;
			font-size: 32rpx;
			line-height: 42rpx;
			color: hsla(0, 0%, 100%, .6);
			text-align: center;
			margin-right:60rpx;
		}
	}
</style>
