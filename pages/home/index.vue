<template>
	<view class="page">
		<view class="top-box">
			<swiper class="banner" :indicator-dots="true" :autoplay="true" :interval="3000" :duration="1000"
				:circular="true" indicator-active-color="#fff">
				<swiper-item v-for="(item,index) in swiperList" :key="index" @click="tourl(item)">
					<image class="swiper-img" :src="item.image" mode="aspectFill"></image>
				</swiper-item>
			</swiper>
			<view class="notice" @click="toclub">
				<view class="box">
					<view class="shu"></view>
					<swiper class="notice-text" :indicator-dots="false" :autoplay="true" :interval="8000"
						:duration="1000" :vertical="true" :circular="true">
						<swiper-item class="notice-text" v-for="(item,index) in new_list" :key="index">
							{{item.title}}
						</swiper-item>
					</swiper>
					<image src="/static/new/notice_more.png" mode="" class="more"></image>
				</view>
			</view>
			<view class="top2">

				<view class="nav2">
					<!-- <view class="nav_list" v-for="(item,index) in nav_list" :key="index" @click="tonav(index,item.uri)">
						<image :src="item.icon" mode=""></image>
					</view> -->
					<view class="nav_lists" @click="util.urlTo('/pages/my/poster')">
						<!-- <image src="/static/iconk5.png"></image>
						iconk3 -->
						<image src="/static/iconk3.png"></image>
						<view class="">邀请好友</view>
					</view>
<!-- 					<view class="nav_lists" @click="util.urlTo('manghelaxin')">
						<image src="/static/iconk3.png"></image>
						<view class="">盲盒拉新榜</view>
					</view> -->
					<!-- <view class="nav_lists" @click="util.urlTo('/pages/my/invitation')">
						<image src="/static/iconk3.png"></image>
						<view class="">邀请榜</view>
					</view> -->
					<view class="nav_lists" @click="jifen">
						<image src="/static/iconk6.png"></image>
						<view class="">积分商城</view>
					</view>
					<view class="nav_lists" @click="util.urlTo('zhuanpan')">
						<image src="/static/iconk4.png"></image>
						<view class="">抽奖</view>
					</view>
					
					<!-- <view class="nav_lists" @click="util.urlTo('chicang')">
						<image src="/static/index_nav5.png"></image>
						<view class="">拉新持仓榜</view>
					</view> -->
					<!-- <view class="nav_lists" @click="util.urlTo('xiaofeibang')">
						<image src="/static/index_nav5.png"></image>
						<view class="">消费榜</view>
					</view> -->
					<view class="nav_lists" @click="util.urlTo('chouqian')">
						<!-- <image src="/static/iconk2.png"></image> -->
						<image src="/static/iconk1.png"></image>
						<view class="">抽签</view>
					</view>
					<!-- <view class="nav_lists" @click="util.urlTo('chuangzuozhe')">
						<image src="/static/iconk1.png"></image>
						<view class="">创作者</view>
					</view> -->
					<!-- <view class="nav_lists" @click="util.urlTo('land')">
						<image src="/static/iconk7.png"></image>
						<view class="">元宇宙</view>
					</view> -->
				</view>

				<view class="tab_list">
					<view class="flex align-center">
						<view class="le" :class="title_act==0?'le ac':'le'" @click="change(0)">数字藏品
							<view class="line" v-if="title_act == 0"></view>
						</view>
						<view class="le" :class="title_act==1?'le ac':'le'" @click="change(1)">盲盒<view class="line"
								v-if="title_act == 1"></view>
						</view>
						<view class="le" :class="title_act==2?'le ac':'le'" @click="change(2)">活动精选<view class="line"
								v-if="title_act == 2"></view>
						</view>
					</view>
				</view>
			</view>
		</view>
		<view class="" v-if="title_act != 2">
			<!-- 列表 发售日历-->
			<view class="content">
				<view class="big" v-if="top_list != ''" v-for="(item,index) in top_list">
					<view class="" @click="util.urlTo('info?id='+item.id)" v-if="item.goods_image">
						<image :src="item.goods_image" mode="aspectFill" class="img"></image>
						<view class="top_float flex align-center" v-if="timer(item.publish_time) ">
							<view class="top_float_nei">
								发售倒计时:<uni-countdown :font-size="12" splitorColor='#fff' color="#fff" :day="item.day"
									:hour="item.hou" :minute="item.min" :second="item.sec"></uni-countdown>
							</view>
						</view>
						<view class="information">
							<view class="flex justify-between align-center">
								<view class="information_title">{{item.goods_name}}</view>

							</view>
							<view class="u-flex">
								<view class="flex align-center" style="font-size: 20rpx;margin-top: 10rpx;">
									<view class="left flex justify-center align-center">
										限量
									</view>
									<view class="right flex justify-center align-center  ">
										{{item.limit_number}}
									</view>
								</view>
								<!-- <view class="flex align-center u-margin-left-30" style="font-size: 20rpx;margin-top: 10rpx;">
								<view class="left flex justify-center align-center">
									剩余
								</view>
								<view class="right flex justify-center align-center  ">
									{{item.show_surplus_number}}
								</view>
							</view> -->
							</view>

							<view class="flex align-center justify-between">
								<view class="flex align-center" style="margin-top:35rpx;" v-if="item.publisher_info">
									<image :src="item.publisher_info.avatar" mode="" style="width:60rpx;height:60rpx;border-radius: 100%;margin-right:10rpx;"></image>
									{{item.publisher_info.name}}
								</view>

								<view class="information_btn">￥{{item.goods_price}}</view>
							</view>

						</view>
					</view>
					<view class="" @click="util.urlTo('box_info?id='+item.id)" v-if="item.box_image">
						<image :src="item.box_image" mode="aspectFill" class="img"></image>
						<view class="top_float flex align-center " v-if="timer(item.publish_time) ">
							<view class="top_float_nei">
								发售倒计时:<uni-countdown :font-size="12" splitorColor='#fff' color="#fff" :day="item.day"
									:hour="item.hou" :minute="item.min" :second="item.sec"></uni-countdown>
							</view>
						</view>
						<view class="information">
							<view class="flex justify-between align-center">
								<view class="information_title">{{item.box_name}}</view>

							</view>
							<view class="flex align-center" style="font-size: 20rpx;margin-top: 10rpx;">
								<view class="left flex justify-center align-center">
									限量
								</view>
								<view class="right flex justify-center align-center  ">
									{{item.limit_number}}
								</view>
							</view>
							<view class="flex align-center justify-between">
								<view class="flex align-center" style="margin-top:35rpx;">
									<image :src="item.publish_image" mode="" style="width:60rpx;height:60rpx;border-radius: 100%;margin-right:10rpx;"></image>
									{{item.publisher}}
								</view>

								<view class="information_btn">￥{{item.box_price}}</view>
							</view>

						</view>
					</view>
				</view>
			</view>
			<view class="lists">
				<view class="big" v-if="list != ''" v-for="(item,index) in list">
					<view class="" v-if="item.goods_image" @click="util.urlTo('info?id='+item.id)">
						<image :src="item.goods_image" mode="aspectFill" class="img"></image>
						<view class="top_float2 " v-if="item.is_sell_out == 1 ">
							<u-icon name="clock" color="#fff" size="32" class="u-m-r-20"></u-icon> 已售罄
						</view>

						<view class="information">
							<view class="flex justify-between align-center">
								<view class="information_title">{{item.goods_name}}</view>

							</view>
							<view class="flex align-center" style="font-size: 20rpx;margin-top: 10rpx;">
								<view class="left flex justify-center align-center">
									限量
								</view>
								<view class="right flex justify-center align-center  ">
									{{item.limit_number}}
								</view>
							</view>
							<view class="flex align-center justify-between">
								<view class="flex align-center" style="margin-top:35rpx;" v-if="item.publisher_info">
									<image :src="item.publisher_info.avatar" mode="" style="width:60rpx;height:60rpx;border-radius: 100%;margin-right:10rpx;"></image>
									{{item.publisher_info.name}}
								</view>

								<view class="information_btn">￥{{item.goods_price}}</view>
							</view>
							<!-- <view class="font24">限量{{item.limit_number}}份</view> -->

						</view>
					</view>
					<view class="" v-if="item.box_image" @click="util.urlTo('box_info?id='+item.id)">
						<image :src="item.box_image" mode="aspectFill" class="img"></image>
						<view class="top_float2 " v-if="item.is_sell_out == 1 ">
							<u-icon name="clock" color="#fff" size="32" class="u-m-r-20"></u-icon> 已售罄
						</view>
						<view class="information">
							<view class="flex justify-between align-center">
								<view class="information_title">{{item.box_name}}</view>

							</view>
							<view class="flex align-center" style="font-size: 20rpx;margin-top: 10rpx;">
								<view class="left flex justify-center align-center">
									限量
								</view>
								<view class="right flex justify-center align-center  ">
									{{item.limit_number}}
								</view>
							</view>
							<view class="flex align-center justify-between">
								<view class="flex align-center" style="margin-top:35rpx;">
									<image :src="item.publish_image" mode="" style="width:60rpx;height:60rpx;border-radius: 100%;margin-right:10rpx;"></image>
									{{item.publisher}}
								</view>

								<view class="information_btn">￥{{item.box_price}}</view>
							</view>

						</view>
					</view>
				</view>
			</view>
		</view>


		<view class="" v-else>
			<view class="activity">
				<view class="activity_list"  @click="util.urlTo('/pages/home/chouqian')">
					<view class="">
						<image src="/static/new/activity_list1.jpg" mode=""></image>
					</view>
					<view class="activity_text">
						<view class="name">《摩云金翅欧鹏》消耗性抽签</view>
						<view class="time">抽签时间：2023年1月8日20:00-1月9日10:00</view>
					</view>
				</view>
				<view class="activity_list" @click="util.urlTo('/pages/my/synthesis')">
					<view class="">
						<image src="/static/new/activity_list2.jpg" mode=""></image>
					</view>
					<view class="activity_text">
						<view class="name">《活动资格卡》合成</view>
						<view class="time">抽签时间：长期开启</view>
					</view>
				</view>
				<view class="activity_list" @click="util.urlTo('/pages/home/integral')">
					<view class="">
						<image src="/static/new/activity_list3.jpg" mode=""></image>
					</view>
					<view class="activity_text">
						<view class="name">钻石商城</view>
						<view class="time">兑换时间敬请期待</view>
					</view>
				</view>
				<view class="activity_list" @click="util.urlTo('/pages/my/poster')">
					<view class="">
						<image src="/static/new/activity_list4.jpg" mode=""></image>
					</view>
					<view class="activity_text">
						<view class="name">金秋送爽拉新活动持续相伴</view>
						<view class="time">积分抽奖积分购，福利多多不限购</view>
					</view>
				</view>
			</view>
		</view>

		<!-- #ifdef H5 -->

		<view v-if="isshow == true" class="flex align-center justify-center floataa">
			<view class="flex align-center bg-white"
				style="padding: 16rpx 33rpx;width: 694rpx;box-shadow: 0px 0px 16rpx 0px rgba(0, 0, 0, 0.14);border-radius: 20rpx;">
				<view class="flex-sub">
					实名认证之后才可以购买数字藏品
				</view>
				<view @click="util.urlTo('../index/shiming')" class="btnbg margin-right-sm"
					style="width: 116rpx;height: 56rpx;">
					认证
				</view>
				<image @click="isshow = false" src="/static/home/close.png" style="width: 22rpx;height: 22rpx;" mode="">
				</image>
			</view>
		</view>
		<!-- #endif -->
		<!-- #ifdef APP-PLUS -->
		<view v-if="isshow == true" class="flex align-center justify-center floataaa">
			<view class="flex align-center bg-white"
				style="padding: 16rpx 33rpx;width: 694rpx;box-shadow: 0px 0px 16rpx 0px rgba(0, 0, 0, 0.14);border-radius: 20rpx;">
				<view class="flex-sub">
					实名认证之后才可以购买数字藏品
				</view>
				<view @click="util.urlTo('../index/shiming')" class="btnbg margin-right-sm"
					style="width: 116rpx;height: 56rpx;">
					认证
				</view>
				<image @click="isshow = false" src="/static/home/close.png" style="width: 22rpx;height: 22rpx;" mode="">
				</image>
			</view>
		</view>
		<!-- #endif -->
	</view>
</template>

<script>
	import uniCountdown from "@/uni_modules/uni-countdown/components/uni-countdown/uni-countdown";
	export default {
		components: {
			uniCountdown
		},
		data() {
			return {
				isshow: false,
				title_act: 0,
				user: {},
				list: [],
				card_list: [],
				top_list: [],
				type: 0,
				cardCur: 0,
				swiperList: [{
						carousel_path: 'https://gimg2.baidu.com/image_search/src=http%3A%2F%2Fimg.zcool.cn%2Fcommunity%2F0137ac5993fb83a801215603767d4c.jpg&refer=http%3A%2F%2Fimg.zcool.cn&app=2002&size=f9999,10000&q=a80&n=0&g=0n&fmt=auto?sec=1651140058&t=0fa9bbc6c763da89c1716066efadb5a5',
						type: 'image'
					},
					{
						carousel_path: 'https://gimg2.baidu.com/image_search/src=http%3A%2F%2Fgss0.baidu.com%2F7Po3dSag_xI4khGko9WTAnF6hhy%2Fzhidao%2Fpic%2Fitem%2Fcb8065380cd79123f8da4ef5a1345982b2b7807d.jpg&refer=http%3A%2F%2Fgss0.baidu.com&app=2002&size=f9999,10000&q=a80&n=0&g=0n&fmt=auto?sec=1651140097&t=68eefbfba9f1f2916a74603e9b734037',
						type: 'image'
					}
				],
				nav_list: [{
						uri: '/pages/home/chouqian',
						icon: '/static/new/index_nav8.jpg'
					},
					{
						uri: '/pages/home/integral',
						icon: '/static/new/index_nav2.png'
					},
					{
						uri: '/pages/my/poster',
						icon: '/static/new/index_nav3.png'
					},

					{
						uri: '999',
						icon: '/static/new/index_nav9.png'
					}
				],
				new_list: [],
				top_list2: ''
			}
		},
		onLoad(e) {
			this.getcar();
			this.getNewList()
			// #ifdef APP-PLUS
			this.util.getVersion();
			// #endif
		},
		onShow() {
			// this.util.getVersion();
			this.list = [];
			this.top_list = []
			this.getUserInfos();
			this.getlist();

		},
		onPullDownRefresh() {
			this.list = [];
			this.top_list = []
			this.getUserInfos();
			this.getlist();

		},
		methods: {
			tonav(index, url) {
				if (url == '999') {
					this.$u.toast('暂未开放')
				} else if (url == '') {
					this.jifen()
				} else {
					uni.navigateTo({
						url: url
					})
				}

				// if (index == 0 || index == 2) {
				// 	uni.navigateTo({
				// 		url: url
				// 	})
				// } else if (index == 1) {
				// 	this.jifen()
				// } else {
				// 	this.$u.toast('暂未开放')
				// }
			},
			jifen() {
				let token = uni.getStorageSync('token')
				console.log(token)
				// #ifdef H5
				window.location.href = `https://h5.cbart.com.cn/index/user/auth_login?token=${token}&type=score`;
				// #endif

				// #ifdef APP-PLUS
				plus.runtime.openURL(`https://h5.cbart.com.cn/index/user/auth_login?token=${token}&type=score`)
				// #endif


			},
			toclub() {
				uni.switchTab({
					url: '/pages/club/index'
				})
			},
			timer(date) {
				let time = new Date().getTime()
				if (date * 1000 > time) {
					return true
				} else {
					return false
				}
			},
			getNewList(e) {

				// this.util.request('index/articles').then(res => {
				// 	this.new_list = res;

				// })
				this.util.request('index/news', {

				}).then(res => {
					this.new_list = res;

				})
			},
			showtost() {
				uni.showToast({
					icon: "none",
					title: '模块暂未开放'
				})
			},
			getUserInfos() {
				this.util.getUserInfo().then(res => {
					this.user = res;
					if (res.real == 0) {
						this.isshow = true;
					} else {
						this.isshow = false
					}
					console.log(this.isshow, 1111111111111111111111)
				})
			},
			change(e) {

				this.title_act = e;
				this.getlist();
			},
			cardSwiper(e) {
				this.cardCur = e.detail.current;
			},
			getcar() {
				this.util.request('index/carousel', {}, 'POST').then(res => {
					this.swiperList = res;

					console.log(this.swiperList)
				})
			},
			tourl(e) {
				if (e.link_type == 1) {
					// #ifdef H5
					window.location.href = e.link_content;
					// #endif

					// #ifdef APP-PLUS
					plus.runtime.openURL(e.link_content)
					// #endif				
				} else if (e.link_type == 2) {
					uni.navigateTo({
						url: '/pages/my/agreement?id=' + e.link_content
					})
				} else if (e.link_type == 3) {
					this.util.urlTo('info?id=' + e.link_content);

				} else if (e.link_type == 4) {
					this.util.urlTo('box_info?id=' + e.link_content);
				}
			},
			getlist() {
				this.list = [];
				this.top_list = []
				if (this.title_act == 0) {
					this.util.request('index/calendar', {}, 'POST').then(res => {
						// this.swiperList = res.top;
						uni.stopPullDownRefresh()

						if (res) {
							for (let i in res) {
								this.top_list = this.top_list.concat(res[i].goods)
							}
						}

						console.log(this.top_list)
						let card_list = this.top_list
						let time1 = new Date().getTime()

						for (let i in card_list) {
							let preTime = new Date(card_list[i].publish_time * 1000).getTime();
							console.log(preTime)
							if (preTime > time1) {
								let time = parseInt((preTime - time1) / 1000);
								let day = parseInt(time / 3600 / 24);
								let hou = parseInt(time / 3600 % 24);
								let min = parseInt(time / 60 % 60);
								let sec = parseInt(time % 60);
								var obj
								obj = {
									day: day < 10 ? '0' + day : day,
									hou: hou < 10 ? '0' + hou : hou,
									min: min < 10 ? '0' + min : min,
									sec: sec < 10 ? '0' + sec : sec
								};
								this.$set(this.top_list[i], 'day', obj.day)
								this.$set(this.top_list[i], 'hou', obj.hou)
								this.$set(this.top_list[i], 'min', obj.min)
								this.$set(this.top_list[i], 'sec', obj.sec)



							} else {
								clearInterval(this.time11)

							}
						}




						this.util.request('index/choiceness', {}, 'POST').then(res => {
							// this.swiperList = res.top;
							uni.stopPullDownRefresh()
							this.list = this.list.concat(res.goods);
							if (res.top) {
								this.top_list = this.top_list.concat(res.top)
							}

						})

					})
				} else if (this.title_act == 1) {
					this.util.request('index/calendar_box', {}, 'POST').then(res => {
						// this.swiperList = res.top;
						uni.stopPullDownRefresh()

						if (res) {
							for (let i in res) {
								this.top_list = this.top_list.concat(res[i].goods)
							}
						}


						console.log(this.top_list)
						let card_list = this.top_list
						let time1 = new Date().getTime()

						for (let i in card_list) {
							let preTime = new Date(card_list[i].publish_time * 1000).getTime();
							console.log(preTime)
							if (preTime > time1) {
								let time = parseInt((preTime - time1) / 1000);
								let day = parseInt(time / 3600 / 24);
								let hou = parseInt(time / 3600 % 24);
								let min = parseInt(time / 60 % 60);
								let sec = parseInt(time % 60);
								var obj
								obj = {
									day: day < 10 ? '0' + day : day,
									hou: hou < 10 ? '0' + hou : hou,
									min: min < 10 ? '0' + min : min,
									sec: sec < 10 ? '0' + sec : sec
								};
								this.$set(this.top_list[i], 'day', obj.day)
								this.$set(this.top_list[i], 'hou', obj.hou)
								this.$set(this.top_list[i], 'min', obj.min)
								this.$set(this.top_list[i], 'sec', obj.sec)

							} else {
								clearInterval(this.time11)

							}
						}

						this.util.request('index/choiceness_box', {}, 'POST').then(res => {
							// this.swiperList = res.top;
							uni.stopPullDownRefresh()
							this.list = this.list.concat(res.goods);
							if (res.top) {
								this.top_list = this.top_list.concat(res.top)
							}
						})
					})
				}
			},
		}
	}
</script>

<style lang="scss">
	.page {
		// background: url('@/static/zhucebg.png') no-repeat;
		// background-size: cover;
		// min-height: 100vh;
		// padding-bottom: 45rpx;
		background:#fafafa;
	}

	.activity {
		padding: 30rpx;

		.activity_list {
			margin-bottom: 40rpx;
			border-radius: 50rpx;
			border: 1rpx solid #dbdbdb;

			image {
				width: 100%;
				height: 270rpx;
				border-radius: 50rpx;
			}

			.activity_text {
				padding: 30rpx 40rpx 35rpx 40rpx;

				.name {
					font-style: normal;
					font-weight: 500;
					font-size: 36rpx;
					line-height: 42rpx;
					letter-spacing: 1rpx;
					color: #000;
					white-space: nowrap;
					overflow: hidden;
					-o-text-overflow: ellipsis;
					text-overflow: ellipsis;
				}

				.time {
					margin-top: 28rpx;
					font-style: normal;
					font-weight: 400;
					font-size: 24rpx;
					line-height: 28rpx;
					letter-spacing: 1.4rpx;
					color: rgba(0, 0, 0, .8);
					overflow: hidden;
					-o-text-overflow: ellipsis;
					text-overflow: ellipsis;
					word-break: break-all;
					display: -webkit-box;
					-webkit-box-orient: vertical;
					-webkit-line-clamp: 2;
				}
			}
		}
	}

	.tab_list {
		margin-top: 30rpx;

		.le {
			font-size: 36rpx;
			color: #9F9F9F;
			font-weight: 400;
			height: 80rpx;
			margin-right: 30rpx;
		}

		.ac {
			color: #282828;
			font-weight: 600;
		}

		.line {
			height: 8rpx;
			width: 80rpx;
			border-radius: 10rpx;
			background-color: #42D0EC;
			margin: 20rpx auto;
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

	.floataaa {
		position: fixed;
		bottom: 50rpx;
		left: 0;
		width: 100%;
	}

	.floataa {
		position: fixed;
		bottom: 117rpx;
		left: 0;
		width: 100%;
	}


	.lists {
		padding: 30rpx;
		padding-top: 0rpx;


		.lists_box {
			margin-bottom: 34rpx;
			margin-left: 30rpx;
			width: 330rpx;
			background-color: #fff;
			box-shadow: 0px 0px 60rpx 0px rgba(0, 0, 0, 0.10196078568696976);
			border-radius: 6rpx;

			.min_img {
				border-radius: 6rpx;
				width: 330rpx;
				height: 324rpx;
			}

			.text {
				padding: 28rpx 0 34rpx 32rpx;
				font-size: 28rpx;
				font-family: Segoe UI-Bold, Segoe UI;
				font-weight: bold;
				color: #282828;

				.price {
					font-size: 28rpx;
					font-family: Segoe UI-Bold, Segoe UI;
					font-weight: bold;
					color: #282828;
					margin-top: 5rpx;
				}
			}
		}


	}

	.banner {


		height: 480rpx;
		border-radius: 7rpx;
		// background-color: #fff;

		margin-bottom: 20rpx;
		width: 100%;



		.swiper-img {
			height: 100%;
			width: 100%;
			background-image: $uni-bg-color;

		}

	}


	.content {
		padding: 30rpx;
		padding-bottom: 0rpx;


	}

	.big {
		background: #FFFFFF;
		box-shadow: 0px 8rpx 30rpx 0px rgba(0, 0, 0, 0.05000000074505806);
		border-radius: 30rpx;
		position: relative;
		margin-bottom: 30rpx;


		.top_float {
			font-size: 28rpx;
			align-items: center;
			justify-content: center;
			padding: 0rpx 26rpx;
			height: 80rpx;
			background: rgba(0, 0, 0, 0.5);
			border-radius: 0rpx 0rpx 30rpx 30rpx;
			color: #fff;
			position: absolute;
			left: 0rpx;
			top: 610rpx;
			width: 100%;
			font-family: Tensentype MeiHeiJ;

			.top_float_nei {
				display: flex;
				align-items: center;
			}
		}

		.top_float2 {
			font-size: 24rpx;
			align-items: center;
			padding: 15rpx 20rpx;
			background: rgba(0, 0, 0, 0.5);
			border-radius: 40rpx;
			color: #fff;
			position: absolute;
			left: 20rpx;
			top: 30rpx;
			font-family: Tensentype MeiHeiJ;
		}

		.img {
			width: 100%;
			height: 690rpx;
			border-radius: 30rpx;
		}

		.information {
			padding: 28rpx 30rpx;

			font-size: 20rpx;
			font-family: Source Han Sans CN-Regular, Source Han Sans CN;
			font-weight: 400;
			color: #848484;

			.information_title {
				font-size: 28rpx;
				font-family: Segoe UI-Bold, Segoe UI;
				font-weight: bold;
				color: #282828;
			}

			.information_btn {
				margin-top: 20rpx;
				font-size: 40rpx;
				font-family: PingFang SC-中粗体, PingFang SC;
				font-weight: bold;
				color: #444444;
			}

		}
	}


	.card {
		background-color: #fff;
		box-shadow: 0px 0px 60rpx 0px rgba(0, 0, 0, 0.10196078568696976);
		border-radius: 62rpx 0px 0px 62rpx;
		margin-left: 30rpx;
		padding-top: 46rpx;

		.card_box {
			overflow-x: auto;
			display: flex;

			.card_list {
				width: 438rpx;
				margin-left: 30rpx;

				.img_box {
					width: 438rpx;
					height: 382rpx;
					position: relative;
					border-radius: 30rpx;

					image {
						width: 100%;
						height: 100%;
						border-radius: 30rpx;
					}

					.time {
						width: 438rpx;
						height: 70rpx;
						line-height: 70rpx;
						text-align: center;
						background-color: rgba(255, 255, 255, 0.5);
						color: #fff;
						font-size: 28rpx;
						border-radius: 30rpx 30rpx 0px 0px;
						position: absolute;
						left: 0;
						top: 0;
					}
				}

				.text {
					width: 396rpx;
					background: #FFFFFF;
					box-shadow: 0px 0px 60rpx 0px rgba(0, 0, 0, 0.10196078568696976);
					border-radius: 42rpx;
					padding: 26rpx 14rpx 14rpx 22rpx;
					box-sizing: border-box;
					position: relative;
					left: 22rpx;
					bottom: 74rpx;

					.text_title {
						font-size: 28rpx;
						font-family: Segoe UI-Bold, Segoe UI;
						font-weight: bold;
						color: #282828;
					}

					.shop_name {
						margin-top: 15rpx;
						font-size: 20rpx;
						font-weight: bold;
						font-family: Segoe UI-Regular, Segoe UI;
						font-weight: 400;
						color: #A1A1A1;
					}



				}
			}
		}
	}

	.title {
		margin: 0rpx 0 42rpx 52rpx;
		font-size: 32rpx;
		font-family: Segoe UI-Bold, Segoe UI;
		font-weight: bold;
		color: #282828;
		display: flex;
		align-items: center;

		image {
			width: 32rpx;
			height: 32rpx;
			margin-left: 12rpx;
		}
	}




	.top2 {
		padding: 40rpx 30rpx;
		padding-top: 0;
		margin-top: -78rpx;
		padding-bottom: 0;
	}

	// .nav2 {
	// 	padding: 0 30rpx 30rpx;
	// 	overflow-x: auto;
	// 	padding-left: 0;
	// 	display: flex;
	// 	align-items: center;

	// 	.nav_list {
	// 		width: 290rpx;
	// 		height: 180rpx;
	// 		margin-right: 20rpx;

	// 		image {
	// 			width: 290rpx;
	// 			height: 180rpx;
	// 			border-radius: 20rpx;
	// 		}
	// 	}

	// 	.nav_lists {
	// 		// margin-right: 44rpx;
	// 		font-size: 24rpx;
	// 		font-family: PingFang SC-常规体, PingFang SC;
	// 		font-weight: normal;
	// 		color: #9F9F9F;
	// 		text-align: center;
	// 		margin-top: 30rpx;
	// 		display: flex;
	// 		flex-direction: column;
	// 		align-items: center;
	// 		width: 20%;

	// 		image {
	// 			width: 80rpx;
	// 			height: 80rpx;
	// 			margin-bottom: 20rpx;
	// 		}
	// 	}

	// }
	.nav2 {
		padding: 0 0rpx 30rpx;
		width: 100%;
		// background: #FFFFFF;
		// box-shadow: 0px 8rpx 24rpx 0px rgba(0, 0, 0, 0.029999999329447746);
		border-radius: 30rpx;
		display: flex;
		align-items: center;
		margin-top: 32rpx;
		flex-wrap: wrap;
	
		.nav_lists {
			// margin-right: 44rpx;
			font-size: 24rpx;
			font-family: PingFang SC-常规体, PingFang SC;
			font-weight: normal;
			color: #9F9F9F;
			text-align: center;
			margin-top: 30rpx;
			display: flex;
			flex-direction: column;
			align-items: center;
			width: 25%;
	
			image {
				width: 100rpx;
				height: 100rpx;
				margin-bottom: 20rpx;
			}
		}
	
	}

	.nav {
		padding: 30rpx;

		width: 100%;
		background: #FFFFFF;
		box-shadow: 0px 8px 24rpx 0px rgba(0, 0, 0, 0.07999999821186066);
		border-radius: 30rpx;

		.nav_top {
			display: flex;
			justify-content: space-between;
		}

		.nav_notic {
			margin-top: 34rpx;
			align-items: center;
			display: flex;
			padding-left: 20rpx;


			image {
				width: 36rpx;
				height: 36rpx;
				margin-right: 30rpx;
			}
		}

		.nav_box {
			width: 190rpx;
			height: 92rpx;
			background: linear-gradient(135deg, #42E7ED 0%, #42D0EC 100%);
			border-radius: 20rpx;
			align-items: center;
			padding: 16rpx;
			box-sizing: border-box;
			font-size: 24rpx;
			font-family: PingFang SC-中黑体, PingFang SC;
			font-weight: 500;
			color: #FFFFFF;

			image {
				width: 60rpx;
				height: 60rpx;
				margin-right: 5rpx;
			}

		}

		.nav_box2 {
			background: linear-gradient(135deg, #B99DFE 0%, #A272F0 100%);
		}

		.nav_box3 {
			background: linear-gradient(135deg, #FFC46B 0%, #FD8F35 100%);
		}
	}

	.notice {
		padding: 0 30rpx;

		.box {
			position: relative;
			bottom: 70rpx;
			background: url('@/static/new/notice_bg.png') no-repeat center;
			background-size: 100% 100%;
			display: flex;
			align-items: center;
			height: 130rpx;
			width: 100%;
			box-sizing: border-box;
			color: #282828;
			// box-shadow: 0px 8px 24rpx 0px rgba(0, 0, 0, 0.07999999821186066);

			image {
				width: 48rpx;
				height: 48rpx;

			}


			.notice-text {
				margin-left: 88rpx;
				height: 76rpx;
				line-height: 76rpx;
				width: 427rpx;
				font-size: 25rpx;
				font-weight: 400;
				color: #8E9091;
				overflow: hidden;
				text-overflow: ellipsis;
				white-space: nowrap;
			}

			.more {
				width: 36rpx;
				height: 36rpx;
				margin-left: 146rpx;
			}
		}
	}

	.top-box {}
</style>
